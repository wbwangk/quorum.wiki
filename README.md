## Quorum
Quorum是基于以太坊的分布式账本协议，具有交易/合约隐私和新的共识机制。

Quorum是[go-ethereum](https://github.com/ethereum/go-ethereum)(以太坊客户端)的一个分支，并根据go-ethereum的发布情况进行更新。

对以太坊的重要改进：

- **隐私** ： Quorum支持私有交易和私有合约，通过公共/私有状态分离和利用[Constellation](https://github.com/jpmorganchase/constellation)，一种点对点加密信息交换，将私有数据定向传输给网络参与者

- **新共识机制** ： 在一个授权的网络中不需要POW / POS，Quorum可以提供多种更适合联盟链的共识机制：

  **基于Raft的共识** - 为更快的出块时间、交易终结和按需创建区块的共识模型
  **Istanbul BFT** --由AMIS提供的一种PBFT启发式共识算法，具有交易终结性。

- **Peer授权** - 使用智能合约的节点/Peer授权，确保只有已知参与者可以加入网络

- **更高的性能** - Quorum比普通geth（指通用以太坊客户端）具有更高的性能

注意：此版本尚不支持QuorumChain共识算法。

### 架构

[![Quorum隐私结构](https://github.com/jpmorganchase/quorum-docs/raw/master/images/QuorumTransactionProcessing.JPG)](https://github.com/jpmorganchase/quorum/wiki/Transaction-Processing#private-transaction-process-flow)

上图是对Quorum使用的隐私体系结构的高级概述。有关这些组件的更深入讨论，请参阅[wiki](https://github.com/jpmorganchase/quorum/wiki/)页面。

## 快速开始

开始使用Quorum的最快捷方式是使用[VirtualBox](https://www.virtualbox.org/wiki/Downloads)和[Vagrant](https://www.vagrantup.com/downloads.html)：

```
git clone https://github.com/jpmorganchase/quorum-examples
cd quorum-examples
vagrant up
# (should take 5 or so minutes)
vagrant ssh
```

现在您已经设置了完整的Quorum环境，让我们运行7节点集群示例。这将启动几个节点，是投票者、区块制作者和非特权节点的混合。

```
# (from within vagrant env, use `vagrant ssh` to enter)
ubuntu@ubuntu-xenial:~$ cd quorum-examples/7nodes

$ ./raft-init.sh
# (output condensed for clarity)
[*] Cleaning up temporary data directories
[*] Configuring node 1
[*] Configuring node 2 as block maker and voter
[*] Configuring node 3
[*] Configuring node 4 as voter
[*] Configuring node 5 as voter
[*] Configuring node 6
[*] Configuring node 7

$ ./raft-start.sh
[*] Starting Constellation nodes
[*] Starting bootnode... waiting... done
[*] Starting node 1
[*] Starting node 2
[*] Starting node 3
[*] Starting node 4
[*] Starting node 5
[*] Starting node 6
[*] Starting node 7
[*] Unlocking account and sending first transaction
Contract transaction send: TransactionHash: 0xbfb7bfb97ba9bacbf768e67ac8ef05e4ac6960fc1eeb6ab38247db91448b8ec6 waiting to be mined...
true
```

我们现在有一个7个节点Quorum 群集，部署了一个从`node 1`发送交易到`node7`的[私有智能合约](https://github.com/jpmorganchase/quorum-examples/blob/master/examples/7nodes/script1.js)（SimpleStorage）（在`sendTransaction`调用中通过在参数`privateFor: ["ROAZBWtSacxXQrOe3FGAqJDyJjFePR5ce4TSIzmJ0Bc="]`中传递node7的公钥表示）。

通过下列命令连接到任意节点并查看：

```
$ geth attach ipc:qdata/dd1/geth.ipc
$ geth attach ipc:qdata/dd2/geth.ipc
...
$ geth attach ipc:qdata/dd7/geth.ipc


# e.g.

$ geth attach ipc:qdata/dd2/geth.ipc
Welcome to the Geth JavaScript console!

instance: Geth/v1.5.0-unstable/linux/go1.7.3
coinbase: 0xca843569e3427144cead5e4d5999a3d0ccf92b8e
at block: 679 (Tue, 15 Nov 2016 00:01:05 UTC)
 datadir: /home/ubuntu/quorum-examples/7nodes/qdata/dd2
 modules: admin:1.0 debug:1.0 eth:1.0 net:1.0 personal:1.0 quorum:1.0 rpc:1.0 txpool:1.0 web3:1.0

# let's look at the private txn created earlier:
> eth.getTransaction("0xbfb7bfb97ba9bacbf768e67ac8ef05e4ac6960fc1eeb6ab38247db91448b8ec6")
{
  blockHash: "0xb6aec633ef1f79daddc071bec8a56b7099ab08ac9ff2dc2764ffb34d5a8d15f8",
  blockNumber: 1,
  from: "0xed9d02e382b34818e88b88a309c7fe71e65f419d",
  gas: 300000,
  gasPrice: 0,
  hash: "0xbfb7bfb97ba9bacbf768e67ac8ef05e4ac6960fc1eeb6ab38247db91448b8ec6",
  input: "0x9820c1a5869713757565daede6fcec57f3a6b45d659e59e72c98c531dcba9ed206fd0012c75ce72dc8b48cd079ac08536d3214b1a4043da8cea85be858b39c1d",
  nonce: 0,
  r: "0x226615349dc143a26852d91d2dff1e57b4259b576f675b06173e9972850089e7",
  s: "0x45d74765c5400c5c280dd6285a84032bdcb1de85a846e87b57e9e0cedad6c427",
  to: null,
  transactionIndex: 1,
  v: "0x25",
  value: 0
}
```

特别要注意值为“0x25”（十进制中的37）的`v`这个字段，它将该交易标记为具有私有载荷（输入）。

## 隐私性演示

有关演示Quorum隐私功能的详细步骤的文档可以在[quorum-examples / 7nodes / README中找到](https://github.com/jpmorganchase/quorum-examples/tree/master/examples/7nodes/README.md)。

## 进一步阅读

更多文档可以在[docs](https://github.com/jpmorganchase/quorum/blob/master/docs)文件夹和[wiki上找到](https://github.com/jpmorganchase/quorum/wiki/)。

## 也可以看看

- [Quorum](https://github.com/jpmorganchase/quorum)：当前存储库
- [Constellation](https://github.com/jpmorganchase/constellation)：隐私交易的点对点加密信息交换
- [Raft共识文档](https://github.com/jpmorganchase/quorum/blob/master/raft/doc.md)
- [Istanbul BFT共识文档](https://github.com/ethereum/EIPs/issues/650)：[RPC API](https://github.com/getamis/go-ethereum/wiki/RPC-API)和[技术文章](https://medium.com/getamis/istanbul-bft-ibft-c2758b7fe6ff)
- [ZSL](https://github.com/jpmorganchase/quorum/wiki/ZSL) wiki页面和[文档](https://github.com/jpmorganchase/zsl-q/blob/master/README.md)
- [quorum例子](https://github.com/jpmorganchase/quorum-examples)：quorum例子群集
- [quorum-tools](https://github.com/jpmorganchase/quorum-tools)：本地集群编排和集成测试工具
- [Quorum Wiki](https://github.com/jpmorganchase/quorum/wiki)

## 第三方工具/库

以下Quorum相关库/应用程序由第三方创建，因此未被摩根大通特别认可。非常感谢开发人员改进Quorum周围的工具！

- [Quorum-Genesis](https://github.com/davebryson/quorum-genesis) - [Quorum的](https://github.com/davebryson/quorum-genesis)一个简单的CL实用程序，用于帮助选民和制作人填充创世文件
- [QuorumNetworkManager](https://github.com/ConsenSys/QuorumNetworkManager) - 可以轻松创建和管理Quorum网络
- [web3j-quorum](https://github.com/web3j/quorum) - web3j Java库的扩展，为Quorum API提供支持
- [Nethereum Quorum](https://github.com/Nethereum/Nethereum/tree/master/src/Nethereum.Quorum) - .NET Quorum适配器
- [ERC20 REST服务](https://github.com/blk-io/erc20-rest-service) - 用于创建和管理ERC-20令牌的Quorum支持的RESTful服务
- [Quorum制作者](https://github.com/synechron-finlabs/quorum-maker/tree/development) - 创建Quorum节点的实用程序

## 贡献

感谢您对贡献Quorum的兴趣！

Quorum以开放源码为基础，我们邀请您提供增强功能。经审核，您必须在我们能够合并之前完成参与者许可协议（CLA）。如果您对捐款流程有任何疑问，请随时发送电子邮件至[quorum_info@jpmorgan.com](mailto:quorum_info@jpmorgan.com)。

## 许可协议

go-ethereum库（即`cmd`目录之外的所有代码）在[GNU Lesser General Public License v3.0](https://www.gnu.org/licenses/lgpl-3.0.en.html)下获得 [许可](https://www.gnu.org/licenses/lgpl-3.0.en.html)，也包含在我们的存储库中的`COPYING.LESSER`文件中。

以太坊二进制文件（即`cmd`目录内的所有代码）在[GNU通用公共许可证v3.0](https://www.gnu.org/licenses/gpl-3.0.en.html)下获得 [许可](https://www.gnu.org/licenses/gpl-3.0.en.html)，该`COPYING`文件也包含在我们的存储库中。