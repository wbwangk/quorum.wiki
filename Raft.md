# 以太坊/Quorum的Raft共识

## 介绍

该目录包含一个基于[Raft](https://raft.github.io/)共识机制（使用[etcd](https://github.com/coreos/etcd)的[Raft实现](https://github.com/coreos/etcd/tree/master/raft)）的实现，作为以太坊默认的工作证明的替代方案。这对于不需要拜占庭容错并且需要更快的出块时间（以毫秒而非秒为单位）和交易终结（不存在分支）的封闭式成员资格/联盟设置非常有用。此外，相对于通过QuorumChain，这种共识机制不会“不必要地”创建空白块，并“按需”有效地创建块。

当以`--raft`标志启动`geth`时，节点将以“Raft模式”运行。

## 一些实现基础

注意：虽然我们使用了Raft协议的etcd实现，但我们更广泛地提到“Raft”来引用Raft协议及其用于达成Quorum / 以太坊的共识。

Raft和以太坊都有自己的“节点”概念：

在Raft中，正常操作中的节点是“领导者”或“追随者”。整个集群有一个单独的领导者，所有的日志条目都必须流过。还有一个“候选人”的概念，但只有在领导人选举期间。我们在这里不会详细介绍Raft，因为通过设计，这些细节对于构建在其上的应用程序是不透明的。

在vanilla 以太坊中，没有像“领导者”或“追随者”那样的东西。网络中的任何节点都可能挖掘一个新区块 - 这与该轮的领先者类似。

在基于Raft的共识中，我们在Raft和以太坊节点之间建立了一对一的对应关系：每个以太坊节点也是一个Raft节点，按照惯例，Raft集群的领导者是唯一会挖掘（或“铸造”）新区块的以太坊节点。铸造者负责像以太坊矿工一样将交易捆绑到一个区块中，但不提供工作量证明。

| 以太坊 | Raft   |
| ---- | ---- |
| 铸造者 | 领导者 |
| 验证者 | 追随者 |

我们共同定位领导者和铸造者的主要原因是（1）方便，因为Raft确保一次只有一个领导者，并且（2）避免从节点铸造区到领导者节点的网络跳跃，所有的Raft写入必须流过它。我们的实现观察了Raft领导层的变化 - 如果一个节点成为领导者，它将开始铸造，如果一个节点失去领导力，它将停止铸造。

有见识的读者可能会注意到，在Raft领导层过渡期间，可能会有一段时间，其中多于一个的节点可能会认为它有铸造职责; 我们在后文中会更详细地描述如何保持正确性。

我们使用现有的以太坊p2p传输层来传递节点之间的交易，但我们仅通过Raft传输层传输区块。它们由铸造者创建并通过Raft从那里流向群集的其余部分，始终以相同的顺序。

当铸造者创建一个区块时，不象vanilla以太坊直接将区块写入数据库并立即成为链的新头部，当区块通过Raft，我们只插入区块或将其设置为链块的新头部。所有节点将在锁定步骤中一起延伸链，因为它们会“应用”自己的Raft日志。

从以太坊的角度来看，Raft通过[node / service.go](https://github.com/jpmorganchase/quorum/blob/master/node/service.go)中的[`Service`](https://godoc.org/github.com/jpmorganchase/quorum/node#Service)接口实现进行集成：“可以注册到节点中的单个协议”。服务的其他例子是，和。[`以太坊`](https://godoc.org/github.com/jpmorganchase/quorum/eth#以太坊)[`ReleaseService`](https://godoc.org/github.com/jpmorganchase/quorum/contracts/release#ReleaseService)[`Whisper`](https://godoc.org/github.com/jpmorganchase/quorum/whisper/whisperv5#Whisper)

## 交易的生命周期

让我们跟随一个典型交易的生命周期：

#### 在任何节点上（无论是铸造者还是验证者）：

1. 该交易通过RPC调用提交给geth。

2. 使用以太坊现有的（p2p）交易传播机制，该交易被广播给所有peer，并且由于我们的集群当前被配置为使用“静态节点”，因此每个交易都被发送到集群中的所有peer。

#### 在铸造者：

3. 它到达铸造者，通过交易池它会被包含在下一个区块（请参阅`mintNewBlock`）中。

4. 区块创建触发一个事件 [`NewMinedBlockEvent`](https://godoc.org/github.com/jpmorganchase/quorum/core#NewMinedBlockEvent)，Raft协议管理器通过它的`minedBlockSub`订阅接收事件。`minedBroadcastLoop`（在Raft/ handler.go中）把这个新区块放到`ProtocolManager.proposeC`通道。

5. `serveInternal`正在通道的另一端等待。它的工作是对区块进行RLP编码并将它们推荐给Raft。一旦它通过Raft流动，这个区块可能会成为区块链的新头（在所有节点上）。

#### 在每个节点上：

6. *此时，Raft达成共识，并将包含我们区块的日志条目附加到Raft日志中。（Raft层发生这种情况的方式是领导者向所有追随者发送一个AppendEntries，它们确认收到该消息。一旦领导者收到了这种确认的法定人数，它会通知每个节点这个新条目已永久提交到日志）。*

7. 通过Raft越过网络后，该区块到达`eventLoop`（它处理新的Raft日志条目）。它已经通过`pm.transport`（是[`rafthttp.Transport`](https://godoc.org/github.com/coreos/etcd/rafthttp#Transport)的一个实例）从领导者处到达。

8. 该区块现在由`applyNewChainHead`处理。此方法检查区块是否扩展链（即它的父节点是链的当前头;请参见下文）。如果它没有延伸链条，它就会被忽略为无操作。如果它确实延伸链，则该区块被验证，然后被写为链的新头[`InsertChain`](https://godoc.org/github.com/jpmorganchase/quorum/core#BlockChain.InsertChain)。

9. 一个[`ChainHeadEvent`](https://godoc.org/github.com/jpmorganchase/quorum/core#ChainHeadEvent)事件被发布，通知监听者一个新区块已被接受。这与我们有关，因为：
- 它从交易池中删除相关的交易。
- 它会从`speculativeChain`的`proposedTxes`删除相关交易（见下文）。
- 它会在（铸造者.go）中触发`requestMinting`，如果有交易处于挂起状态，则告诉节点计划新区块的铸造。

交易现在可以在集群中的所有节点上使用，并且具有完整的最终性。由于Raft保证存储在其日志中的条目的单一排序，并且因为承诺的所有内容都保证保持不变，因此不会分叉构建在Raft上的区块链。

## 扩展链，比赛和正确性

Raft负责就哪些区块应被接纳进入链条达成共识。在最简单的情况下，通过Raft的每个后续块都会成为链条的新头。

然而，在罕见的情况下，我们可能会遇到一个已经通过Raft的新区块，我们无法冠以链条的新头。在这些情况下，当按顺序应用Raft日志时，如果我们遇到父区块目前不是链的头部的块，我们简单地跳过日志条目作为无操作。

发生这种情况的最常见情况是领导层变动。领导者可以被认为是推荐人或代理人，他们应该是铸造者 - 通常情况下，只有一个推荐人 - 但我们并不依赖于同时只有一个推荐人。在这样的转换过程中，有可能两个节点都在短时间内进行铸造。在这种情况下将会有一场比赛，成功扩展连锁的第一个区块将会赢，而比赛的输家将被忽略。

考虑下面这个可能发生的例子，试图扩展链的Raft条目表示为：

`[ 0xbeda Parent: 0xacaa ]`

`0xbeda`新块的ID 在哪里，并且`0xaa`是其父级的ID。这里，初始铸造者（节点1）被分片，节点2作为铸造者接管。

```
 time                   block submissions
                   node 1                node 2
  |    [ 0xbeda Parent: 0xacaa ]
  |
  |   -- 1 is partitioned; 2 takes over as leader/铸造者 --
  |
  |    [ 0x2c52 Parent: 0xbeda ] [ 0xf0ec Parent: 0xbeda ]
  |                              [ 0x839c Parent: 0xf0ec ]
  |
  |   -- 1 rejoins --
  |
  v                              [ 0x8b37 Parent: 0x8b37 ]

```

分区恢复后，在Raft层节点1将重新提交`0x2c52`，并且生成的序列化日志可能如下所示：

```
[ 0xbeda Parent: 0xacaa - Extends! ]  (due to node 1)
[ 0xf0ec Parent: 0xbeda - Extends! ]  (due to node 2; let's call this the "winner")
[ 0x839c Parent: 0xf0ec - Extends! ]  (due to node 2)
[ 0x2c52 Parent: 0xbeda - NO-OP.   ]  (due to node 1; let's call this the "loser")
[ 0x8b37 Parent: 0x8b37 - Extends! ]  (due to node 2)

```

由于在“获胜者”之后被序列化，所以“失败者”条目不会延伸链，因为当我们应用该条目时，其父（`0xbeda`）不再位于链的头部。这个“胜利者”早先扩展了同一个父亲（ `0xbeda`），然后`0x839c`再扩展它。

请注意，每个块都被Raft接受并在日志中序列化，并且此“扩展”/“无操作”指定在我们的实现中处于较高级别。从Raft的观点来看，每个日志条目都是有效的，但在Quorum-Raft级别，我们选择哪些条目将被“使用”，并且实际上将延伸链条。这种链式扩展逻辑是确定性的：在集群中的每个节点上都会发生同样的确切行为，保持区块链同步。

还请注意我们的方法与vanilla 以太坊的“最长有效链”（LVC）机制有何不同。LVC用于解析最终一致的网络中的分叉。因为我们使用Raft，区块链的状态非常一致。在Raft设置中不能有分叉。一旦添加了一个块作为链的新头部，就可以在整个群集中完成，并且它是永久的。

## 铸造频率

默认情况下，我们不会比每隔50毫秒更频繁地创建块。当新的交易进来时，我们会立即创建一个新块（所以等待时间很短），但是如果自从最后一个块起至少50ms，我们将只铸造一个块（所以我们不会用块填充Raft）。该速率限制实现了交易吞吐量和延迟之间的平衡。

50ms的默认值可通过`--raftblocktime`标志进行配置。

## 推测性铸造

我们的方法与vanilla以太坊的不同之处在于我们引入了一种新的“推测性铸造”的概念。对于基于Raft的以太坊共识的核心功能，这不是严格要求，而是一种优化，可以在块之间提供更低的延迟（或：更快的交易“最终性”。）

一个区块需要一段时间才能通过Raft（共识）成为链头。如果我们在创建新块之前同步等待块成为链的新头，那么我们收到的任何交易都需要更多时间才能进入链。

在推测性铸造中，我们允许在父区块通过Raft进入区块链之前创建一个新区块（及其提案给Raft）。

由于这可能会重复发生，这些块（每个块都有对其父块的引用）可以形成一种链。我们称之为“推测链”。

在推测链形成的操作过程中，我们跟踪了交易池中已经进入区块（在推测链中）而尚未进入区块链（并且随即[`core.ChainHeadEvent`](https://godoc.org/github.com/jpmorganchase/quorum/core#ChainHeadEvent)发生）的交易子集。 这些被称为“提议交易”（参见speculative_chain.go）。

由于“竞赛”的存在（正如我们上面详述的那样），有可能在推测链中间的某个区块最终没有成为链条。在这种情况[`InvalidRaftOrdering`](https://godoc.org/github.com/jpmorganchase/quorum/raft#InvalidRaftOrdering)下会发生一个事件，我们相应地清理推测链的状态。

目前这些推测链的长度没有限制，但我们计划在未来增加对此的支持。因此，在Raft停止执行的情况下，铸造者可以背对背创建任意多个块。

### 在一个推测链中陈述

- `head`：最后创建的推测块。这可能是`nil`因为最后创建的块已经包含在区块链中。

- `proposedTxes`：一些区块链中已提交给Raft的交易集，但尚未包含在区块链中。

- `unappliedBlocks`  ：已经提交给Raft但尚未提交给区块链的区块队列。

  - 在制作一个新块时，我们将它排入队列末尾
  - `accept` 被调用以在其被接收到区块链中时移除最旧的推测块。
  - 当[`InvalidRaftOrdering`](https://godoc.org/github.com/jpmorganchase/quorum/raft#InvalidRaftOrdering)发生时，我们展开队列，从队列的“新结束”中弹出最近的块，直到找到无效块。我们必须重复删除这些“较新”的推测块，因为它们都依赖于我们所知道的块并未包含在区块链中。

- `expectedInvalidBlockHashes`：构建在无效块上的块集合，但尚未通过Raft传递。我们将它们移回原来的位置。当这些非延伸块通过Raft返回时，我们将它们从推测链中移除。当我们不应该这样做时，我们使用这套产品作为“防范”，试图削减推测链。

## Raft传输层

我们通过内置到etcd Raft的HTTP传输层来传输块。这也是（至少在理论上）可以使用内置于以太坊的p2p协议作为Raft的传输。在我们的测试中，我们发现默认的etcd HTTP传输在高负载下比p2p更可靠（至少在geth中实现）。

Quorum默认监听50400端口作为Raft传输，但这可以通过`--raftport`标志进行配置。

## 初始配置和颁布成员资格更改

目前基于Raft的共识要求集群中的所有*初始*节点都配置为将其他节点预先列为[静态peer节点](https://github.com/以太坊/go-以太坊/wiki/Connecting-to-the-network#static-nodes)。这些enode ID URI *必须*包含一个`raftport`查询字符串参数，指定每个peer的Raft端口：例如`enode://abcd@127.0.0.1:30400?raftport=50400`。请注意，`static-nodes.json`文件中的enodes的顺序在所有peer中都必须相同。

要从集群中删除节点，请附加到JS控制台并发出`raft.removePeer(raftId)`，其中`raftId`是您希望删除的节点的编号。对于群集中的初始节点，此数字是静态peer列表中节点的enode ID的1索引位置。一旦从集群中删除节点，它就是永久的; 这个Raft ID在将来不能重新连接到集群，并且该节点必须用新的Raft ID的重新加入集群。

要将节点添加到群集，进入JS控制台并发送`raft.addPeer(enodeId)`。请注意，与静态peer JSON文件中列出的enode ID类似，此enode ID应包含查询字符串参数`raftport`。此调用将分配并返回尚未使用的Raft ID。`addPeer`之后，在`--raft`之后使用标志`--raftjoinexisting RAFTID`启动新的geth节点。

## 常问问题

### 您可以拥有单节点还是双节点群集？更一般地说，你可以有偶数个节点吗？

群集可以容忍导致法定（多数）可用的故障。所以两个节点的集群不能容忍任何故障，三个节点可以容忍一个故障，五个节点可以容忍两个故障。典型的Raft集群具有奇数个节点，因为偶数不提供容错优势。

### 如果你不假设铸造者和领导者是同一个节点会发生什么？

没有什么困难的原因，他们不可能有所不同。我们只是将铸造者和领导者作为优化来共同定位。

- 它可以节省一个网络通话，将通信块传送给领导者。
- 它提供了一个简单的方法来选择一个铸造者。如果我们不使用Raft领导者，我们必须在更高层次上进行“铸造者选举”。

此外，甚至可能同时运行多个铸造者，但对于哪些区块会延伸链路会产生竞争，从而降低集群的生产力（请参阅上面的“比赛”）。

### 我以为在基于Raft的区块链中没有分叉。什么是“推测性铸造”？

“推测链”不是区块链中的分叉。它们代表已经通过Raft发送的一系列块（“链”），之后每个块可能实际上或可能不实际最终被包括在*区块链中*。

### 交易可以逆转吗？由于Raft日志条目可以忽略为“无操作”，这是否意味着交易反转？

不。当包含新块的Raft日志条目被忽略为“无操作”时，其交易将保留在交易池中，因此它们将被包含在链中的未来块中。