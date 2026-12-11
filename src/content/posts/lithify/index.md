---
pubDatetime: 2026-11-15T10:00:00Z
title: 我怎么用 Rust 实现了自己的 BitTorrent Client：Lithify
featured: false
draft: false
description: 我怎么实现 BitTorrent Client
---

我使用 Rust 写了 Lithify：一个 BitTorrent client，支持下载、上传、magnet link、DHT、多任务。它有基础的 GUI，也可以把 CLI 部署在 server 上，通过 API 控制各项设置。

我的目标是做出世界上最好的 BitTorrent client。现在离目标还很远，但已经具备一个基础 client 所需的功能。

![Lithify](lithify.png)

实现过程中，我遇到了很多有意思的问题，于是我写了这篇文章，记录其中有趣和微妙的地方。内容主要涉及消息收发、带宽控制、cache 的组织、block buffer，以及 DHT 的原理与实现。

文章里讲到的问题，都是我在 BitTorrent 开发中实际遇到的，但其中的很多思想并不局限于 BitTorrent，而是软件工程通用的。批处理（batch）、增量哈希（incremental hashing）、如何避免阻塞（blocking）、如何设计和组织 cache，这些问题在别的软件里也会遇到。

DHT 可能是个例外，它更像是 BitTorrent 里孤立的部分，在其他软件里相对少见，不过我觉得它很有意思。所以，你可以把这篇文章当作一篇技术随笔，而不是一篇专门讲解 BitTorrent 的文章，在茶余饭后阅读。

后文提到的大部分设计原理，都有图片辅助理解。谢天谢地，我们现在有 AI 了，但做出这些图还是花费了我很大一番工夫（我知道，我知道，所有人都不喜欢读文字，任何一篇有图的文章，都会先看图的）

让我们正式开始吧。

## BitTorrent 是什么

对于不熟悉 BitTorrent 的读者，我简要介绍一下什么是 BitTorrent。在常见的 client/server 结构下，client 从 server 下载数据。下载的人越多，server 的负荷越大，每个人能分到的下载带宽就更少，client 的表现就是下载慢。

BitTorrent 的目标就是让 client 和 client 之间互相传输数据：每个 client 既从其他人（BitTorrent 术语叫 peer）那里下载数据，也同时向其他人上传数据。某种程度上，可以认为 server 也是一个 client。

BitTorrent 是 P2P 的代表性应用（如果不是最有代表性的应用的话）。注意这里的 P2P 是个技术性术语，指的是 peer-to-peer，也就是使用「人人为我，我为人人」的思想设计的软件。

年纪稍大的读者应当记得迅雷，迅雷就是一个 BitTorrent client。换句话说，迅雷加速下载的能力，很大程度上就是通过 BT 和 P2P 获得的。（尽管迅雷在 BitTorrent 世界里的名声不太好，但它很出名，我拿它来举例子）

## 我为什么要自己写一个 BitTorrent Client

时间退回到我开始实现自己的 client 之前。当时，我在一台树莓派上 7×24 运行 BitTorrent client。我发现那个 client 的 web UI 偶尔会卡顿：添加一个新下载任务时，web UI 迟迟没有反应，添加完成后，新任务也没有显示在列表里。

2024 年左右，中国 ISP 开始打击 PCDN。PCDN 用户通常上传很多、下载很少，ISP 通过 upload/download ratio 判断用户有没有在用 PCDN。一些人为了绕过检测，就打起了 BitTorrent 的主意。他们「下载」只是为了刷下载量，下载的数据甚至不写入磁盘，而是直接丢弃。我很气愤：我本着「人人为我，我为人人」的精神上传，带宽却被这些假冒的 peer 抢占，真正需要数据的 peer 反而拿不到数据。

这两件事，再加上我想挑战一下自己，让我产生了自己写一个 client 的想法。我写它，不是因为它简单，而是因为它复杂。HTTP 是 client 和 server 一对一通信，BitTorrent client 却要同时和多个 peer 通信、协调。真正写起来，还是遇到了不少没预见的问题。

## 我给 Client 定了哪些目标

在开始前，我先给我的 client 立了几个大目标（目标要大，这样才能遇到无法满足的问题，才能决定怎么取舍，才有挑战）

1.  速度快。谁不喜欢下载得快呢？
2.  资源消耗少。我还要在树莓派上运行呢，资源并不是那么充足的。
3.  指令立刻响应。还记得我的 web UI 曾经卡住？

## BitTorrent 基础知识

在具体讲设计之前，先介绍一些 BitTorrent 的基础知识。

### torrent 文件

torrent 文件是待下载内容的元数据，记录了目录结构。所有文件在逻辑上被视为一个整体，再拆成 piece 和 block。通常总共有 2000–4000 个 piece，每个 piece 附带一个哈希；block 是传输时的单元，固定 16 KiB。torrent 的身份由 info_hash 标识：info_hash = SHA1(.torrent 文件中 info 字典的原始 bencode 编码字节)

简单来说，不管下载的是几个文件，在 torrent client 的视角里，都只有一个大文件。这个大文件拆成许多 piece，每个 piece 附带一个 hash，client 可以检查每一个 piece 是否有效。而一个 piece 又由很多 16 KiB 的 block 组成，这些 block 是 peer 之间传输数据的固定单元。

![Torrent files, pieces, blocks and hashes](torrent-layout.svg)

### bencode

bencode 是一种序列化和反序列化的标准，类似 JSON。这篇文章里不会涉及太多细节。

### tracker

为了实现 P2P，首先要知道还有哪些 peer 对这个 torrent 感兴趣，才能知道可以从哪些 peer 下载。tracker 是一种中心化服务，记录了某个 info hash 当前有哪些活跃 peer。向 tracker 请求其他节点以及声明自身存在的消息，叫 announce。

## Lithify 的总体设计

整个 client 分为 5 个主要系统：

![Independent subsystems](overall-design.svg)

各子系统作为独立 Tokio 任务运行，通过 channel 交换命令、事件和结果。

- **Transmit Manager**：每个 torrent 一个，负责管理各个连接、选择下一个要下载的 piece，以及控制带宽。
- **Conn Manager**：每个 peer 的 BitTorrent 协议栈，负责发送请求和接收数据。
- **Announce Manager**：管理 tracker 列表，定时 announce。
- **DHT System**：维护 DHT（分布式哈希表），一种不依赖 tracker 也能找到 peer 的系统。
- **Cache Manager**：网络和 IO 之间的中间层，负责把网络层的大量随机小 IO 转换成少量连续大 IO 再写入磁盘。

## 一些深思熟虑的设计

### 批量消息处理 Batch Msg Processing

下载时，主控系统 Transmit Manager 要从多个 peer 的连接中收取数据。如果每收到一个数据包都唤醒 Transmit Manager 一次，每次唤醒的固定开销就比较大。我采用批处理的方式解决这个问题。

批处理方式的灵感来自网卡 NAPI：与其每来一个包就中断一次，不如只通知一次，之后由驱动主动轮询，把攒下的包一次处理掉。这里也是两方分工：Conn Manager 管收，队列从空变成非空时通知一次；Transmit Manager 管取，收到通知后主动来取，一次取走一批。

方案一（图左），每来一条消息就立刻推给 Transmit Manager 处理，一条一条走完整流程。

方案二（图右）把推送改成了拉取。以图为例，Msg 1 到达时 Conn Manager 只通知一次。Transmit Manager 先做完当前的工作，这期间 Msg 2、Msg 3 陆续到达，在队列里攒着。等它主动来取，一次取走三条消息。

![Batch Msg Processing](batch-processing.svg)

图里标黄的 Expensive work，指的是写数据、更新 piece 状态、选新的 block 向 peer 请求这些工作。方案一每来一条消息就触发一遍；方案二积累几条消息后一起处理，从而减少消息分发和调度的次数。

### Piece Picker：决定 piece 的下载顺序？

一个 torrent 被拆成很多 piece，先下哪个？

不同的 client 有不同的目标：

1. 想尽快下完的，通常选 rarest first。
2. 要边下边播的，则选 sequential，按顺序一个个拿。

我优先实现了 rarest first，因为我定的目标里第一条就是快，rarest first 在速度方面比 sequential 有优势。

#### rarest first

rarest first 是 torrent client 的常见策略：先拿最稀缺的 piece，让它尽早扩散出去，整个网络的可用性也就更高。反过来，如果一个 piece 只有少数 peer 持有，持有它的 peer 一旦下线，这个 piece 就可能暂时没人能提供。

用 rarest first，需要随时掌握每个 piece 有多少 peer 持有，并动态维护这份稀缺度统计：peer 加入、离开，或者发来 Have 消息，统计都要跟着变。

选择 piece 时，我们先跳过本机已有的 piece，再按持有者的数量给剩下的 piece 排名：持有某个 piece 的 peer 越少，这个 piece 就越稀缺。然后，我们从最稀缺的 piece 开始找，选出当前 peer 持有的、最稀缺的那一个。

举个例子：如果当前 peer 并不持有最稀缺的那个 piece，这个 piece 再稀缺，我们也无法选择它，只能跳过。然后继续往后看，直到找到当前 peer 持有的、最稀缺的一个 piece。

图里演示了这个过程：第一步，P3 排在候选的第一位，于是选中它；P3 下载到本机后，下一次选择时会被排除，顺着往下就轮到 P4。再往后 Peer C 离开、Peer D 加入，持有数重算，候选换成了 P2。

![Rarest First](rarest-first.svg)

#### rarest first 就够了吗

每个 peer 按照稀缺度排名选择 piece，不同 peer 选中的往往不是同一个 piece。但 piece 要所有 block 到齐才算完成，于是很多 piece 已开始下载却尚未完成，这就是进行中的 piece。

进行中的 piece 还会带来额外开销。这些 piece 的写入位置分散在文件各处，原本可以顺序写的数据变成了随机写。缓存失去空间局部性，利用率降低。

为了提高缓存利用率，进行中的 piece 越少越好。给一个 peer 选 block 时，先看这个 peer 有没有进行中的 piece。如果有，优先从这些 piece 里选择尚未请求的 block。等这些 piece 的所有 block 都请求过了，才按 rarest first 开新的 piece。

#### 一个 piece 没下载完的时候，发生了什么

直觉上，一个包含 16 个 block 的 piece，每秒能收到 16 个 block，一秒就能下完。实际没这么理想：一个 piece 只有所有 block 都到了才算完成，只要有一个 block 慢了，整个 piece 就没法完成。

![One Slow Peer, Two Unfinished Pieces](slow-fast-peers.svg)

例如，图里两块 piece 的大部分 block 都是快 peer 送来的，每块只剩一个 block 要由慢 peer 提供。快 peer 负责的 block 已经完成，这两块 piece 却完不成。原因在于，piece 要所有 block 到齐才能校验；分配给慢 peer 的 block 没到，整个 piece 就卡住了。慢 peer 的请求散得越开，被它拖住的 piece 就越多。

#### slow pool 和 fast pool

那两块 piece 卡住的原因是慢 peer 和快 peer 的请求混在一起：piece 里只要有一个慢 block 就能拖住整块 piece。

要解决这个问题，一个办法是索性不连接慢 peer。但慢 peer 虽然慢，仍然能提供可用的带宽。要想保留慢 peer 的话，就要把快慢 peer 分离，设法让慢 peer 不会拖慢 piece。如果让慢 peer 单独负责慢 piece，快 peer 的下载就不会因为某个 block 被分给慢 peer 而卡住。

这样，快池保证下载速度，慢池把这部分原本会被浪费的带宽也用上，同时不拖慢快池。

两个池子选 piece 的策略也不一样。快池按 rarest first，优先开稀缺的 piece；慢池反过来，优先选最不稀缺的。

慢池这么选，是因为慢 peer 本来就慢。慢池里的一块 piece 要想尽快收齐，得靠多个慢 peer 并行下载。如果选最不稀缺的 piece，别的慢 peer 多半也持有这个 piece，可以一起下载。反过来，要是选了一块又稀缺、又只有这个慢 peer 拥有的 piece，这块 piece 的下载速度就完全取决于这个慢 peer。其他 peer 没法参与这个 piece 的下载，这块 piece 的完成速度就慢，占用的 cache 也就没法腾出来给其他 piece 用。

![Peers share pieces within each pool. Fast pieces complete while a slow piece is still downloading.](peer-pool-timeline.svg)

#### 凭什么判定这个 peer 是慢的

在 lithify 里，判断 peer 快慢的依据是 slot time。slot time 是一个 peer 平均交付一个有效 block 的耗时。

举个例子：向同一个 peer 并行请求 4 个 block，120 ms 后全部收到，平均 30 ms 收到一个 block，slot time 就是 30 ms。

有些 peer 的 RTT 虽然高，但可以并行发出多个请求，这些 peer 的带宽依然很大。对这类 peer，slot time 并不会太大——计算机的经典故事：永远不要低估一辆装满硬盘在公路上狂奔的卡车的带宽。

slot time 比单次 RTT 更能反映本端收到有效 block 的速度。RTT 要等响应回来才算得出，RTT 度量的是一次往返；slot time 度量的则是一个 peer 真正占据一个 block slot 的时间。

slot time 的单位是秒，这是有意设计的：我用 1/slot_time 作为带宽的替代指标。

快和慢是相对的，在实际实现里，并不设固定的速度门槛，而是把所有 peer 按照相对速度分成快慢两类。把 peer 按 1/slot_time 从大到小排序，依次累加它们的速度；当累计速度达到所有 peer 速度之和的 85% 时，已累加的这批 peer 进入快池，其余较慢的 peer 则进入慢池。

slot time 的统计方式可以按需调整，只需保证单位仍是秒。实现里，每个 piece 中最后到达的几个 block，其请求者的 slot time 会相应变大，这进一步缓解了慢 peer 拖住整个 piece 的问题。（更深一层的原因是，这种方法让 peer 和 scheduler 的 slot time 之和，与 piece 的 slot time 保持守恒。）

### 带宽控制 BW control

为了尽量下载得快，最好按照 peer 的能力发送对应的请求，但首先怎么知道一个 peer 能提供多少带宽？

每个 peer 的速度不同，要想获得最快的下载速度，就要先测出对方的可用带宽。测带宽时要让链路一直有数据在传。如果一次只发一个请求，我们就测不出高 RTT、高带宽链路的真实容量，所以一次要发一批请求。但发得太多，请求会在对方那里排队，把 RTT 推高。怎样在拿到最大带宽的同时，保持尽量低的延迟？

最直接的做法是一问一答：请求一个 block，收到再请求下一个。每个 block 16 KiB，每次都要等一个 RTT。RTT 是 100 ms 的话，一秒只能拿到 10 个 block，也就是 160 KiB/s。这时不管对方带宽是 1 MiB/s 还是 100 MiB/s，我们拿到的速度都一样，链路大部分时间空着，在等我们发下一个请求。

所以我们要同时保持多个在途请求，让链路上一直有 block 在传。需要多少个，取决于带宽和 RTT 的乘积，也就是 BDP（Bandwidth-Delay Product）。带宽是每秒能送出的数据量，RTT 是数据走一个来回的时间；两者相乘，就是填满链路所需的在途数据量。这里的 delay 取 RTT，因为一个请求要走完一个来回才算结束。

对方带宽为 8 MiB/s、RTT 为 100 ms 时，BDP 是 800 KiB，大约 50 个 block。inflight 少于 BDP 时，每多一个请求，速度就提高一些，RTT 基本不变。

但如果多发一些，留些余量，会有排队问题。在途请求量（也就是 inflight）到达 BDP 时，在途数据已经把链路填满了。对方按自己的发送能力送出 block，多出来的请求只能排在队尾，等前面的 block 发完。

这时链路仍然是满负荷的，每秒送达的数据量由带宽决定，不会因为队列变长而增加。多出来的请求只是让队列更长。

RTT 则会被排队时间拉长。我们测的 RTT 是从发出请求到收到 block 的时间，请求在队尾等待的这段时间也计算在内。队列越长，后面的请求等得越久，RTT 就越大。

这也是图里 inflight 和 RTT 两条曲线同时在 BDP 处拐弯的原因：BDP 之前缺的是在途请求，BDP 之后多出来的是排队延迟。

![Too few requests leave the link idle. Past the BDP, extra requests only queue and raise RTT.](bw-inflight.svg)

排队在 BT 里的代价不只是 RTT 变长。请求发给某个 peer 后，这个 block 就算作已请求；在超时或被重新分配之前，其他 peer 不会再来请求它。

队列越长，这些 block 到得越晚。piece 要所有 block 到齐才能完成，这些没完成的 piece 就一直占着缓存。这正是前面慢池要解决的问题，也说明 inflight 不是越多越好，目标是把 inflight 控制在 BDP 附近。

难点在于，BDP 的两个因子要用相反的方式测：带宽要多发请求才能测出上限，最小 RTT 要少发、排空队列才测得准。我们借鉴了 BBR 的思路，让每个 peer 在几个阶段之间切换：

- **Startup**：inflight 每个 RTT 翻一倍，往上探带宽，直到连续两轮涨幅很小。
- **ProbeBW**：围绕估出的 BDP 周期性地放大、缩小 inflight：放大用来试探带宽，缩小用来排空队列。
- **SlowDown**：RTT 偏高或最小 RTT 过期时，减少 inflight，排空队列。
- **ProbeRTT**：只留少量 inflight，测一个干净的 RTT。

图里的底色对应四个阶段：浅紫是 Startup，浅蓝是 ProbeBW，浅橙是 SlowDown，浅绿是 ProbeRTT。蓝色曲线是 inflight，看左轴；橙色曲线是 RTT，看右轴。四个阶段从左往右依次展开。

Startup 阶段，inflight 每 RTT 翻一倍，呈阶梯式上升，直到带宽增长变得很小；链路开始排队后，RTT 也随之上升。

Startup 之后的 SlowDown 把 inflight 降到 Startup 期间测得的 BDP 的一半，排队被消化，RTT 回落到最小 RTT 附近。

之后进入 ProbeBW：一轮有八个周期，每个周期是一个 RTT。ProbeBW 把 inflight 先放大到 1.25 倍 BDP，再缩到 0.75 倍 BDP，之后六个周期回到 1 倍 BDP。在这段 ProbeBW 周期里，RTT 整体缓慢爬升。

最小 RTT 过期后，进入 SlowDown 阶段，把目标 inflight 设为 0，等待所有已发请求完成，RTT 反而冲到峰值。

随后 ProbeRTT 只留 4 个 inflight，RTT 又降回最小 RTT。

之后 ProbeBW 重新开始，RTT 很快再次上升。

![inflight on the left axis, RTT on the right. RTT creeps up through ProbeBW, peaks in SlowDown, and only ProbeRTT brings it back to min RTT.](bw-phases.svg)

标准的 BDP 模型里，inflight 达到 BDP 时链路刚好填满，不再排队，RTT 应该稳定在最小 RTT。图里却不是这样。原因是，计算 inflight 时，有意为 RTT 选择了一个比最小 RTT 稍大的估计值。之所以要留这个余量，是因为 BT 的 RTT 和 TCP 的 RTT 有所不同。

TCP 的 RTT 几乎全是网络时间，包一到，内核立刻回 ACK。BT 的 RTT 不同：从发出请求到收到整个 block，中间还夹着对方处理请求的时间。如果 block 恰好在对方的 cache 里，这段耗时可以忽略；但如果要从磁盘读，或者对方正忙着给别的 peer 上传，或者触发对方的上传限速，请求就得多等一阵。

![A block RTT includes the peer's work. Min RTT comes from the luckiest case, when the block is already cached.](bw-rtt.svg)

正因如此，最小 RTT 只代表最理想的那一次，大多数请求的 RTT 都会更大。有些 client 在收到请求后不会立刻响应，而是积攒一段时间批量处理，测出的 RTT 就更不准确。这些因素叠加，如果用最小的 Min RTT 计算 BDP，inflight 就会偏少，对方一读盘，链路就会空着。所以要留一点余量。

这个余量带来的直接结果是，inflight 比对方能处理的稍多一些。多出来的请求会在对方那里排队，队列也会慢慢变长。图上 ProbeBW 期间 RTT 的缓慢上升就来自这里。

RTT 的峰值来自已经排队的请求：虽然新请求停止了，但已经排队的请求仍会陆续返回。等待时间最长的请求，测到的 RTT 自然最大。这也解释了为什么必须定期进入 ProbeRTT：如果不主动排空队列，积压会一直抬高测到的 RTT。

### block 请求的开始到结束

一个 block 请求从发出到结束，会经历几个步骤：picker 选中一个 block 后，我们向 peer 发出请求，并记下发送时间。peer 把 16 KiB 数据发回来，我们找到对应的请求，算出这次请求的 RTT 和交付速率，交给带宽控制。数据随后进入 block buffer，等待写入 cache。

容易忽略的是顺序。协议并不要求 peer 按照请求的先后顺序回复，先发出的 Req A 完全可能比后发出的 Req B 晚到。所以收到 block 时，我们按它所属的 piece 和位置找到对应的请求，而不是假设它对应最早发出、尚未完成的请求。RTT 也按每个请求自己的发送时间计算，迟到的旧请求不会影响其他请求的统计。

请求发出去以后，我们可能又不需要这个 block 了。原因可能是请求超时，可能是分配给慢 peer 的 block 被快 peer 接管，也可能另一个 peer 已经先把同一个 block 送到了。在协议里，要告诉对方不再需要这个 block，就得发一个 Cancel 消息。但 Cancel 发过去时，block 可能已经在返回的路上，结果有两种：

- **来得及**：peer 还没开始发，收到 Cancel 就把请求丢掉。支持 Fast 扩展的 peer 会回一个 Reject，明确告诉我们这个请求结束了。
- **来不及**：block 已经在路上，和 Cancel 擦肩而过，照样送到我们这里。

![Responses are matched by request. A cancel either stops the block, or crosses it on the wire.](block-request.svg)

发出 Cancel 的那一刻，我们并不知道会是哪一种。能不能先把这个请求当成已结束，直接从 inflight 里减一？这等于把对方可能还在处理的请求算成已完成。带宽控制看到 inflight 低于 BDP，会马上补发新请求，但对方要处理的请求可能并没有减少，这样真实的 inflight 就超过了 BDP。多出来的请求就要排队，RTT 随之上升，正是上一节想避免的情形。

所以，我们在一段时间内仍把取消后的请求计入 inflight，直到收到 Reject、收到 block，或者等待超时，才从 inflight 里减一。来不及取消的 block 也不浪费：只要这个 block 还需要，就照常使用；如果已经从其他 peer 那里收到了同一个 block，才作为重复数据丢弃。

### async cancel safe：让接收任务随时响应

这一节讲的是 Rust 的 future 和 Tokio，不关心 Rust 的读者可以直接跳过。

接收任务同时做两件事：一是从 socket 读 peer 的消息，二是处理 Transmit Manager 发来的命令。这些命令，比如取走收到的消息、上报统计，都希望随到随处理。这也是开篇立下的目标之一：指令立刻响应。

三种写法里，前两种是朴素做法，分别会让命令被迫等待、让解析状态丢失；第三种是我们现在的做法。

#### 方案一：读完一条消息，再处理命令

```rust
loop {
    while let Ok(cmd) = cmd_rx.try_recv() {
        handle_cmd(cmd);
    }

    // 等整条消息读完，期间什么都做不了
    let msg = read_one_msg(&mut socket).await?;
    handle_msg(msg);
}
```

问题出在等待上。例如，正文才收到 12 KiB，接收任务还卡在等最后 4 KiB，这期间到达的命令只能等待：接收任务无法取走该取的 block，也无法上报该上报的统计。peer 越慢，命令被耽搁的时间就越久。可以对照本节末尾的图，先看最上面一栏。

#### 方案二：用 `select!` 同时等两者

```rust
loop {
    tokio::select! {
        Some(cmd) = cmd_rx.recv() => handle_cmd(cmd),
        msg = read_one_msg(&mut socket) => handle_msg(msg?),
    }
}

async fn read_one_msg(socket: &mut TcpStream) -> Message {
    let mut header = [0u8; 13];
    socket.read_exact(&mut header).await?;   // 进度在 future 里

    let mut body = vec![0u8; body_len];
    socket.read_exact(&mut body).await?;     // 同上
    ...
}
```

这种做法让命令可以及时处理，但又引入了一个隐蔽的问题。读消息的进度——头部填到第几个字节、正文收了多少——都存在 `read_one_msg` 这个 future 里。`select!` 一旦切到命令分支，就会把这个 future drop 掉，进度也跟着丢失；而已经读进 `header`、`body` 的字节，已经从 socket 里取走了。

下一轮只能从当前位置接着读：剩下的 4 KiB 正文被当成新消息的开头，长度、类型全对不上，后续解析都会错位。这对应的是图里第二栏的情形。

这种性质有个专门的名字：cancel safe。一个 future 在 `.await` 处被 drop 时，既不丢数据，也不留下错位的状态，才算是 cancel safe。比如 `read` 就是 cancel safe 的：要么读到数据，要么一个字节都不读。`read_exact` 则不是 cancel safe。它可能已经把一部分字节读进了 buffer，future 被 drop 时，调用方不知道读到了哪里，也没法接着读。

#### 方案三：把解析进度移出 future

```rust
struct Reader<T> {
    socket: T,
    offset: usize,   // 已经读到的位置
}

impl<T: AsyncRead + Unpin> Reader<T> {
    async fn read_one(&mut self, buf: &mut Buf) -> io::Result<Message> {
        // 从 self.offset 接着读，正文写进 buf
        ...
    }
}

let mut buf = Buf::new();

loop {
    tokio::select! {
        Some(cmd) = cmd_rx.recv() => handle_cmd(cmd),
        msg = reader.read_one(&mut buf) => handle_msg(msg?),
    }
}
```

`select!` 还在，命令照样能随时处理。不同的是，进度不再放在 future 里：已读到的位置存在 `Reader` 的 `offset` 里，正文 buffer 由外面持有，按参数传进来。future 只是临时借用 `offset` 和 `buf`，被 drop 时，保存在 `Reader` 里的 `offset` 和外面的 `buf` 都不会丢失。下一轮 `read_one` 从 `offset` 接着读，正文继续写进同一块 `buf`。

两个问题都解决了：命令不再被慢 peer 挡住，中途被打断也不用从头解析。下图把三个方案放在同一条时间线上对照。

![Three panels on one timeline. Approach 1: one blocking read spans the slow 16 KiB body, so GetIoMsg and ReportStat wait until it returns. Approach 2: select! serves each command on arrival but drops the read future after 12 KiB; the next read takes the tail as a new header and restarts the body at offset 0, so the parse never recovers. Solution: the parse state and the 12 KiB live in the struct, the read resumes at 12 KiB, and the next message parses cleanly. Hollow circles mark events; body tone is the offset the lane believes it is at.](cancel-safe.svg)

### piece cache

每收到一个 16 KiB 的 block 就写一次盘，一次写入的固定开销全摊在这 16 KiB 上。校验也需要整块 piece 的数据，如果先写入磁盘、再读回来计算 SHA1，就会多一次磁盘读取。所以我们在内存里放一层 cache：block 先在 cache 缓冲区中合并成大块，再写入磁盘，SHA1 也直接在内存里计算。

#### Why not mmap?

我读过一篇文章，讲数据库为什么不该用 mmap。这些理由放在这里同样成立：

1. 缺页的时机无法控制。写入 16 KiB 时如果正好缺页，操作系统要先把文件页读进内存，整个任务就会阻塞在这里，和「指令立刻响应」冲突。
2. 待下载文件的总大小经常超过内存容量。哪些数据该留在内存、哪些可以回收，我们比操作系统更清楚；让内核替我们决定，未必更好。文件特别大时，mmap 还会占用大量页表。
3. 脏页什么时候刷回磁盘由内核决定，因此刷写造成的阻塞时机也无法控制。
4. 最后，也算挑战一下自己。

#### cache 的设计

![Torrents A, B and C borrow buffers from the shared Cache Manager. Letters identify slot owners and colors show slot states. Reads and flushes run in the background.](cache-design.svg)

Cache Manager 是一个独立任务，由同一个 Session 里的所有 torrent 共用。Cache Manager 维护固定数量的 slot，每个 slot 装一段固定大小的 sub-piece（下一节解释为什么要这样拆）。

当 Transmit Manager 需要写入某段 sub-piece 时，它会向 Cache Manager 借一个 slot，并拿到一个 lease。谁持有 lease，谁就独占这段缓冲区；lease 释放后，这段缓冲区重新由 Cache Manager 管理。

读盘和写回都交给后台阻塞任务，Cache Manager 只负责记账和调度，本身不会因磁盘 IO 而阻塞。slot 有四种状态：空、clear（和磁盘一致）、dirty（有还没写回的数据）、flushing（正在写回）。需要释放 slot 时，Cache Manager 可以直接释放 clear 的 slot，dirty 的 slot 则要先写回。

#### 为什么需要 sub-piece

不同 torrent 的 piece 大小不同，如果直接以 piece 为单位在 cache 里调度，slot 的大小就很难统一。所以再拆一层，把 piece 切成固定大小的 sub-piece（我们取 512 KiB），cache 只按 sub-piece 分配和回收，不同 torrent 就能共用同一套 slot。

#### 即使一块 piece 还没收齐，前半段也可以先腾位

目标很直接：缓存利用率尽量高，IO 尽量少。

先看最直接的做法：我们等一块 piece 的所有 sub-piece 都收齐，再从头计算整块 piece 的 SHA1，校验通过后写入磁盘，最后归还缓存。这个做法逻辑很简单，代价是这块 piece 从第一个字节到达，到最后一个字节写入磁盘，会一直占用缓存。一块 piece 往往有几 MiB，同时下载的 piece 又不止一块。前面说过，只要有一段被慢 peer 拖住，整块 piece 就无法完成，它占用的缓存也就一直腾不出来。

能不能不等到收齐？可以，突破口在 SHA1 本身。SHA1 是流式计算的：字节按顺序读入，读到一半可以停下，把中间状态存起来，过一会儿再接着读入，结果和连续计算完全一样。它只有一个要求：顺序。必须从第一个字节开始，不能跳过任何一个字节。

拿图里这块 piece 来说，它分成 4 段 sub-piece，到达顺序是 Part 4、Part 1、Part 2、Part 3。

Part 4 来得最早，按 hash 顺序却排在最后，所以还不能把它读入 SHA1。Part 1 到了，马上读入开始计算；Part 2 到了，接着读入计算。到这一步，Part 1 和 Part 2 的数据已经读入 SHA1，它们留在内存里的唯一用处就只剩写盘。如果现在写，这两个 slot 就能释放，腾给其他 piece 用。

校验还没出结果就先写盘，不怕写进去的是坏数据吗？不太怕。绝大多数 piece 都能通过校验，这些 piece 本来就需要写盘，提前写入并没有多花成本。万一校验失败，这块 piece 不会被标记为已完成；数据重新下载后会覆盖写一次，代价只是多一次写入。

那 Part 4 呢？它早就收齐了，看起来也可以先写盘腾位。可它还没被 SHA1 算过。现在把它写出去，等 Part 3 到了、算完，就得把 Part 4 从磁盘读回来接着算。先写一次、再读一次，就是两次 IO 开销，换来的只是中间一小段时间的空位，不划算。所以在 SHA1 完成 Part 4 之前，Part 4 尽量留在缓存里。

![4 sub-pieces complete out of order. Each hashed sub-piece becomes evictable after its flush completes.](cache-incremental-sha1.svg)

#### 避免 thrashing

没有进展的 dirty 缓冲区不能一直占着 slot：如果不驱逐它，slot 耗尽后就没有可用的缓存，下载就被阻塞了。

回收缓存时，常见回收方法是按 LRU 回收，但如果回收时不加限制，也会出问题。缓存一紧张，排队等 slot 的请求就多，要驱逐的 slot 也多。如果驱逐频繁到连一直有新 block 到来的活跃 piece 也会被驱逐，那就会产生恶性循环：slot 写回之后变成 clear，随即被驱逐。可同一段 sub-piece 的下一个 block 马上就到，cache 只能再把它从磁盘读回来，同一段 sub-piece 马上又被读回 cache，也就是上一次驱逐是完全无用的。

缓存持续紧张时，同一段 sub-piece 反复写回、驱逐、再读入，这段 sub-piece 在磁盘和缓存之间不断读写，这就是 thrashing。thrashing 必须避免，哪怕要付出代价。

我们的做法是加一个时间限制：只有距离上次写入超过 3 秒的 dirty 缓冲区，才会被写回。3 秒没有新的 block，说明这段 sub-piece 的写入已经停下，这时驱逐它，不太可能马上又被调回。而还在接收 block 的，即使 slot 紧张也不写回。代价是这些数据至少多占 3 秒缓存，等待 slot 的请求也要跟着推迟。

#### Flush and copy on write

写回要花时间。这段时间里又有 block 要写进同一段缓冲区，最直接的做法是等写回结束，可这样写入方就被磁盘拖住了，违背了指令立即响应的目标。另一种做法是每次写回前先复制一份交给后台，谁也不用等，可大多数写回期间根本没有新写入，这次复制就白做了。

我们的做法是 copy on write，把复制推迟到真正需要的那一刻：写回期间没人来写，就不复制；真有写入，才复制一次。

![Cache writes finish independently of flush. A write to a shared buffer adds one copy.](cowbuf-flush.svg)

开始 flush 时，`CowBuf::clone()` 把 `Owned` 缓冲区移进 `Arc`。缓存里的 `CowBuf` 和后台写回任务各持一个引用，共用原来的字节。

```rust
fn clone(&mut self) -> Self {
    match self {
        CowBuf::Owned(b) => {
            let s = Arc::new(b.take().unwrap());
            *self = CowBuf::Shared(Some(s.clone()));
            Self::Shared(Some(s))
        }
        CowBuf::Shared(a) => CowBuf::Shared(a.clone()),
    }
}
```

写入触发 `deref_mut()`。缓冲区已独占时直接写。如果缓冲区还在 `Arc` 里，就尝试用 `Arc::try_unwrap` 取回，如果无法转为独占，说明实质上缓冲区正在被共享，此时则复制。

```rust
fn deref_mut(&mut self) -> &mut T {
    match self {
        CowBuf::Owned(b) => b.as_mut().unwrap(),
        CowBuf::Shared(a) => {
            let arc = a.take().unwrap();
            let inner = match Arc::try_unwrap(arc) {
                Ok(owned) => owned,
                Err(arc) => (*arc).clone(),
            };
            *self = CowBuf::Owned(Some(inner));
            self.deref_mut()
        }
    }
}
```

复制完成后，写入方立即写进新版本，后台 flush 任务同时继续写回旧版本。新版本标为 dirty，留到下一轮写回。

### block buffer：已经有了 piece cache，为什么还要 block buffer？

接收任务从 socket 读出一条 piece 消息（里面是一个 block），把 block 交给 Transmit Manager 写进 cache，再回来读下一条。可是「写进 cache」不是一次立刻完成的操作：这段 sub-piece 在 cache 里对应一段缓冲区，Transmit Manager 要先拿到这段缓冲区的 lease。

Transmit Manager 未必马上就能拿到 lease。sub-piece 可能还没从磁盘读上来；即使对应的缓冲区已经在 cache 中，也可能正被其他任务借用，无法立刻使用。

接收任务如果停下来等，吞吐会受影响。更糟的是，整个传输会被 cache 卡住，连与这段 lease 无关的 block 也只能一起等。

block 正文已经收进内存，不能丢；接收任务也不能停下来等 lease。解决方法是：先给这个 block 一段临时缓冲区，也就是 block buffer。每个 block buffer 装一个 block，通常 16 KiB。每接收一个 block，接收任务就从共享的 block buffer 池里取一个，把正文读进去。缓冲区交给 Transmit Manager 后，接收任务继续读下一条消息。

Transmit Manager 按 sub-piece 把收到的 block 分组暂存。对应 sub-piece 的 lease 一到，就把这一组 block 依次拷进这段 sub-piece 的缓冲区，再归还 block buffer。一批 block 只借一次 lease，一次拷完，这也是前面 batch processing 的另一个例子：把陆续到达的零散 block 攒成一批处理。

下图说明 block buffer 的原理。池子只画了 4 个 slot。7:0、9:0、7:1 依次到达，这里的 7:0 表示 sub-piece 7 的第 0 个 block，其余同理。

每到一个 block，接收任务就借走一个 buffer，池子里对应的 slot 变成虚线空框。数据存在 block buffer 里，由 Transmit Manager 持有。

与此同时，Cache Manager 从磁盘读 sub-piece 7 和 sub-piece 9。读取 sub-piece 7 的任务先完成，lease 7 先传给 Transmit Manager。

Transmit Manager 把 7:0 和 7:1 写进 lease 7 对应的 cache 缓冲区。写完后，这两个 block buffer 归还到 block buffer 池。9:0 继续等 sub-piece 9 的 lease。lease 没到之前，block 暂存在 buffer 里，接收任务接着收下一个。

![Blocks of pieces 7 and 9 borrow slots from the shared session pool while storage reads run. Cache Manager lends lease 7, and Transmit Manager writes only 7:0 and 7:1 into it, then returns their slots. Piece 9 blocks keep waiting.](block-buffer.svg)

block buffer 池由所有连接共用。缓冲区归还后可以再次借出，省掉每个 block 一次内存分配。池子固定 256 个 block buffer，合起来约 4 MiB。这个上限同时也提供了背压：cache 处理不过来时，池子会耗尽。

下图说明背压怎么生效。池子同样只画了 4 个 slot。block 依次到达，每到一个 block，接收任务就借走一个 buffer，池子里的空位逐个变成虚线空框。

与此同时，Cache Manager 在读 sub-piece 7 和 sub-piece 9。两个读取任务都尚未完成，block 就一直积累在 Transmit Manager 一侧。4 个 slot 全部借出后，9:2 到达时已经没有可用的 block buffer。接收任务读完这条消息的头就停下，正文留在 TCP 接收缓冲里。

block buffer 耗尽后，接收任务停止读取，inflight 不下降，我们也不再补发新请求。等其他 block buffer 被归还、池子里有了空余，接收任务就能重新拿到 block buffer，继续读取。这样，网络下载速度就能自适应 IO 的速度。

![When no lease arrives, the shared pool runs out. Conn Manager stops reading, so requesting and receiving both pause, and TCP slows the peer.](block-buffer-backpressure.svg)

## DHT

### 什么是 DHT

tracker 是中心化的。tracker 一旦下线，peer 就没法通过它获取其他 peer 了。DHT 就是为了解决这个问题：没有 tracker，peer 也能互相发现。

DHT 基于 Kademlia（BEP 5），本身就是一个分布式系统。peer 列表不集中放在一台服务器上，而是分散存放在所有参与 DHT 的节点上，每个节点只保存其中一部分。

这些节点本身就是下载的参与者，同时也承担了原来 tracker 保存 peer 列表的职责。

下面简单介绍 DHT 的原理。

某个 info hash 的 peer 列表并不集中存放在某一个节点上，而是分散存储在 DHT 网络中离这个 info hash 最近的一小部分节点上。这里的近，指的是节点的 ID 和 info hash 在 XOR 距离上接近。

每个节点有一个 160 位的 ID，和 info hash 一样长，节点和 torrent 落在同一个 ID 空间里。两个 ID 的距离，是把它们按位异或（XOR）后得到的数值。info hash 和节点 ID 开头相同的位越多，距离越近。

我们通过一轮轮询问找到这些最近的节点。Kademlia 为这个查询定义了 find_node 命令。我们向一个节点发送 find_node，它就会从自己的路由表里返回离 info hash 最近的几个节点。我们再向这些新节点发送同样的 find_node，不断重复，直到找不到更近的节点。

同理，其他节点也会来向我们询问。这时我们就从自己的路由表里找出离目标最近的节点，返回给对方。

找完之后，我们留下最近的 8 个节点，向其中回复过我们的节点发送 announce_peer 命令。这条命令请求对方把我们的地址和端口记在这个 info hash 名下，表示我们正在下载对应的 torrent。之后其他 peer 向这个节点发送 get_peers 请求查询这个 info hash 时，它就会返回我们的地址，对方因此能找到我们。

其他节点通过 announce 发来的 peer 信息，我们会保存 15 分钟，过期后会被清除。这一方面让我们存的条目不会太多；另一方面，协议里没有 unannounce 命令，我们只能把过期视为对方不再感兴趣。这样做不会有问题，因为如果对方仍然感兴趣，它会再次发送 announce，刷新这条记录。

收到 announce，也说明我们就是离对方感兴趣的 info hash 最近的几个节点之一。

![XOR distance on the first 8 bits, and an iterative lookup that asks up to 5 nodes per round, gets closer each round, then announces to the 8 closest.](dht-lookup.svg)

这套机制能工作的前提是，路由表里要有节点。如果路由表里一个节点也没有，就无从发起一轮轮询问。所以全新启动时，所有的 DHT client 都会预先配置几个公开的 bootstrap 节点，先向它们查询，把返回的节点填进路由表。

### prefix bucket

两个 ID 的 XOR 距离，主要由它们从哪一位开始不同决定。和我们前 i 位完全相同、第 i+1 位不同的节点，与我们的 XOR 距离有一个共同特点：高 i 位全为 0，只有低 160-i 位可能非零。所以这些节点的距离都落在同一个区间内。我们按共享前缀的长度分 bucket，每个 bucket 最多放 8 个节点。

把 ID 空间看成一棵二叉树，每一层按一位分成左右两支。我们的 ID 是其中一条从根到叶的路径，沿途每一层离开这条路径的分支，就是一个 bucket，编号就是已经共享的位数。160 位的 ID 有 160 层，对应 160 个 bucket。

160 位画不下，所以图里用 4 位 ID 来说明 bucket 的划分方法，原理和 160 位相同。

![A 4-bit ID space as a binary tree with our ID 1011. Each branch off our path is one bucket: 0xxx is bucket 0, 11xx bucket 1, 100x bucket 2, 1010 bucket 3.](dht-bucket-tree.svg)

我们的 ID 是 1011。0000–0111 这些 ID 到我们的距离都在 8–15 之间，所以都分在蓝色的 bucket 0。1100–1111 这些 ID 到我们的距离都在 4–7 之间，所以都分在绿色的 bucket 1。1000–1001 这些 ID 到我们的距离都在 2–3 之间，所以都分在黄色的 bucket 2。1010 到我们的距离是 1，分在紫色的 bucket 3。

整个网络里，bucket 0 的节点占一半，bucket 1 占四分之一，每深一层再少一半。每个 bucket 的容量只有 8 个：远处的 bucket 面对大量节点，只挑几个代表；近处的 bucket 里节点本来就少，几乎都能留下。

路由表一共只有 160 × 8 个位置，但每个距离量级上都留了节点，不管目标在哪，通常都有离它不远的节点可以问。

![160 buckets indexed by bits shared with our ID, 8 nodes each. Bucket 0 keeps 8 of about N/2 nodes, deep buckets have only a few and keep all of them.](dht-prefix-bucket.svg)

我们用数组存这 160 个 bucket，下标就是共享前缀的长度。新节点到来时，我们根据它和我们的 ID 共享多少位前缀，也就是 XOR 距离有多少个前导 0，就能确定它应该进入哪个 bucket。

### 在严格 O(k) 时间内，查找和 X 最近的 k 个节点

其他 peer 发来 find_node X 时，我们要在自己的路由表里找出离 X 最近的 k 个节点，返回给对方。X 是某个 info hash。

常见的做法是遍历路由表里的节点，逐个算距离，排序后取前 k 个。开销和节点总量相关。

我分析了 XOR 距离和 bucket 的性质，在此基础上设计了一种理论复杂度更优的算法。对任何 X，它都能在严格的 O(k) 时间内得到精确的、最接近 X 的 k 个节点。

就我所知，其他主流客户端里，没有哪个能在严格 O(k) 的时间里拿到精确的最近 k 个节点。要么完整遍历所有节点换取精确结果，时间至少是 O(n)；要么把开销压到接近 O(k)，但返回的只是近似的最近 k 个。

下面简要说明我们的做法。

关键在于 XOR 距离的性质。一个 bucket 里所有节点到 X 的距离，都落在同一个区间内。区间只由 bucket 编号和 X 决定。也就是说，虽然不知道每个节点具体有多远，但任何 bucket 里面的节点，最终距离一定落在这个区间里。

进一步，可以从数学上分析出，不同 bucket 的区间互不重叠。对于每个 bucket，其中所有节点到 X 的距离都有可以预先计算的上下限；根据我们的 ID 和 X，就能直接确定这些上下限，并按距离区间从小到大访问 bucket，不需要额外排序。

按这个顺序遍历 bucket，只查看有可能包含答案的 bucket，一旦凑够 k 个节点就停止。需要检查的节点数由 k 决定，因此时间是严格的 O(k)。

![A 4-bit example with our ID 1011 and target 1100, keeping the 3 closest. Each bucket covers a fixed distance range. Buckets 1 and 2 are visited until 3 nodes are found, with the 3rd closest at distance 4. Buckets 3 and 0 lie entirely farther and are skipped, so only 3 of 10 nodes are visited.](dht-bucket-skip.svg)

假设我们的 ID 是 1011，target X 为 1100，k 为 3，其他规则和真实路由表相同。我们可以算出每个 bucket 里节点到 X 的距离区间。这几个 bucket 按区间从小到大排序，顺序是 1、2、3、0，我们按这个顺序访问 bucket。

bucket 1 到 X 的距离区间是 0–3，里面有节点 13 和 14，到 X 的距离分别是 1 和 2。接着是 bucket 2，区间 4–5，里面有节点 8，距离是 4。取满 3 个节点，停止。bucket 3 的区间只有 6，bucket 0 的区间是 8–15，都整段排在已取到的节点之后，不会有更近的节点。路由表里一共 10 个节点，只读了 3 个。

1、2、3、0 这个顺序，可以直接从我们的 ID 和 X 的 XOR 距离算出来。X 是 1100，我们的 ID 是 1011，两者的 XOR 距离是 0111。距离的每一位对应一个 bucket：这一位是 1 的排在前面，按编号升序；是 0 的排在后面，按编号降序。0111 的最高位是 0，后三位都是 1，所以 bucket 1、2、3 先访问，bucket 0 最后。

IPv4 和 IPv6 各维护一张这样的表。

### IPv4 NAT 和防火墙

很多 IPv4 节点在 NAT 后面，有一些 IPv6 节点也有防火墙。它们主动发来请求时，我们能收到请求，我们的回复也能顺着 NAT 打开的映射回去。但如果我们主动向它们发起请求，数据包会被 NAT 或者防火墙挡住，我们就没法获得它们的回复。

因此，如果只因为节点请求过我们，就不加判断地把它收进路由表，这些位于 NAT 或防火墙后的节点很快会占满 bucket。我们无法主动向这些节点发起访问，路由表的运行也会受到影响。这不仅影响我们自己，还会影响其他 peer：其他 peer 向我们发送 find_node 时，我们会把这些节点作为结果返回，但其他 peer 同样无法连接位于 NAT 或防火墙后的节点。也就是说，我们向其他 peer 返回了不可达的节点。

因此，路由表应该优先保存能够主动连接的节点，尽量避免保存位于 NAT 或防火墙之后、无法主动连接的节点。

我们通过 reachable 标志来实现这种偏好，优先保留 reachable 节点。

![A node behind NAT or a firewall can reach us and get our reply, but our own request to it is dropped.](dht-nat.svg)

### peer 来来往往，要找到正确的 peer

上一节说到，能够主动连接我们的节点，不一定能接受我们的主动连接。每个 bucket 又只有 8 个位置，节点还不断上线、下线，因此需要一套规则决定哪些节点可以留在 bucket 中，同时尽量避免防火墙后的不可达节点进入路由表。

我们给每个节点记一个 reachable 标志。一个节点只有在回复了我们主动发出的请求之后，才会被标记为 reachable。节点主动来请求我们，只能说明它联系过我们；出现在 find_node 的回复里，只能说明其他节点知道它。这两种情况都不能证明我们可以主动连接这个节点，所以只能暂时把它设为 unreachable。

如果当前 bucket 有空位，不管 reachable 与否，新节点都直接加入路由表。当 bucket 满了，新来节点是 reachable 的时候，才可以顶替掉一个 unreachable 的节点。

我们向 bucket 里的节点发请求时，如果请求超时，这个节点可能已经下线，此时会将它移出 bucket。空出的位置由候补节点补上；补位时，我们优先选择 reachable 的节点，没有 reachable 节点时，再用 unreachable 节点补位。

![Only a reply to our request marks a node reachable. A new node is added to a free slot, replaces an unreachable node when it is reachable, or is added to the backup queue matching its flag. Each backup keeps 8 and drops the oldest when full. On timeout the node is removed and a reachable backup refills the slot first.](dht-reachable.svg)

## 写在最后

回顾整个开发过程，最大的感受有两点。

第一，重构是常态。很多设计一开始看着成立，后来才发现有本质问题，适应不了实际情况。缓存就是例子。一开始我专注在零拷贝上，觉得少复制一次总是好的。后来发现，零拷贝下有些阻塞问题很难处理，用拷贝反倒能轻松解决。

协议层也一样。当时先发现数据没法按协议解析，查了一阵才发现，是读取消息的 future 读到一半被 drop，剩下的字节被当成下一条消息的头。后来才知道，这类问题有个专门的术语，叫 cancel safe。原因清楚之后，才慢慢改造出修复方案。

第二，细节比预想的多得多。当你觉得完成了 80% 的时候，其实还剩 80% 的工作没做。多任务同时下载、recheck 的设计和实现，单独看都不算太大的功能。但真正要集成这些功能，没那么简单。

这两点几乎解释了开发里的大部分返工。设计不是一次写完的，是在实现里被现实一点点纠正的。

写这篇文章，是想把这些取舍讲清楚。如果某个设计对你有用，或者帮你少踩一个坑，那就值了。感谢你读到这里，希望这篇文章不会让你觉得浪费时间。
