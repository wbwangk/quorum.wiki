## 什么是Quorum？

Quorum是基于以太坊的分布式账本协议，旨在为金融服务行业提供支持交易和合约隐私的授权以太坊实现。

Quorum包括Go以太坊客户端（又名geth）的简约分支，因此利用了以太坊开发人员社区所开展的工作。

Quorum的主要功能以及因此对公开以太坊的扩展如下：

- 交易和合约隐私
- 多种基于投票的共识机制
- 网络/Peer权限管理
- 更高的性能

Quorum目前包括以下部分：

- Quorum节点（修改的Geth客户端）
- Constellation - 交易管理器
- Constellation - Enclave（飞地）

尽管Quorum设计时考虑了金融服务用例，但其实现并非金融服务专用，因此适用于有兴趣使用以太坊但需要上述主要功能的其他行业。

### 背景阅读

有关Quorum的设计原理和背景的更多信息，请阅读[**Quorum白皮书**](https://github.com/jpmorganchase/quorum-docs/blob/master/Quorum%20Whitepaper%20v0.1.pdf)，查看[Hyperledger平台](https://drive.google.com/open?id=0B8rVouOzG7cOeHo0M2ZBejZTdGs)或观看Hyperledger项目技术指导委员会会议于2016年9月22日的[演示文稿](https://drive.google.com/open?id=0B8rVouOzG7cOcDg4UkxqdTBacm8)。

## 逻辑体系结构图

![img](https://github.com/jpmorganchase/quorum-docs/raw/master/images/Quorum%20Architecture.JPG)

## 组件概述

### Quorum节点

Quorum节点有意设计成轻量级的分支，以便它可以继续利用在不断发展的以太坊社区内正在进行的研发。为此，Quorum未来会紧跟geth的版本更新。

Quorum节点包括以下对geth的修改：

1. '工作证明'共识算法已被'QuorumChain'共识取代，这是一种基于投票的共识机制。
2. P2P层已被修改为仅允许与授权节点的连接。
3. 区块生成逻辑已被修改，以用新的“全局公共状态根”替换“全局状态根”检查。
4. 区块验证逻辑已被修改，以用'全局公共状态根'替换区块头中的'全局状态根'
5. 帕特里夏状态树被分成两部分：一个是公共状态树和一个私有状态树。
6. 区块验证逻辑已被修改以处理“私有交易”
7. 交易创建已被修改，以允许交易数据被加密哈希代替，以便在需要时保护私有数据
8. 尽管Gas本身仍然存在，但Gas定价已被移除

### Constellation

[Constellation](https://github.com/jpmorganchase/constellation)是以安全的方式提交信息的通用系统。它与用PGP加密消息的MTA（消息传输代理）网络相当。它不是区块链专用的，并且可能适用于许多其他类型的应用程序，如果您希望在交易对手网络中单独密封消息交换。Constellation模块由两个子模块组成：Constellation节点（用于`PrivateTransactionManager`的Quorum 缺省实现）和Enclave。

#### 交易管理器

Quorum交易管理器负责交易隐私。它存储并允许访问加密的交易数据，与其他参与者的交易管理器交换加密的有效载荷，但无法访问任何敏感的私钥。它将Enclave用于加密功能（尽管Enclave可以由事务管理器自己托管）。

事务管理器是安静的/无状态的，并且可以轻松地进行负载平衡。

有关交易管理器如何与Enclave交互的详细信息，请参阅[交易处理和隐私](https://github.com/jpmorganchase/quorum/wiki/Transaction-Processing)页面。

#### Enclave（飞地）

分布式账本协议通常利用密码技术来保证交易真实性、参与者身份验证和历史数据保存（即通过一个密码散列数据链）。为了实现关注点分离，以及通过并行化某些密码操作来提供性能改进，包括对称密钥生成和数据加密/解密在内的大部分密码工作都委托给了Enclave。

Enclave与交易管理器携手合作，通过独立管理加密/解密来加强隐私。它拥有私钥，实质上是一个与其他组件隔离的“虚拟HSM”。

同样，有关Enclave的更多详细信息，请参阅[交易处理和隐私](https://github.com/jpmorganchase/quorum/wiki/Transaction-Processing)页面。