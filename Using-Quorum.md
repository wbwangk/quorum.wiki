## 运行Quorum

请参阅[自述文件](https://github.com/jpmorganchase/quorum/blob/master/docs/running.md)，了解有关如何初始化一个Quorum网络和按不同角色启动Quorum节点(`Maker`、`Voter`、观察者）。

## 开发智能合约

Quorum使用标准的[Solidity](https://solidity.readthedocs.io/en/develop/)编写智能合约，通常这些智能合约的设计可以像以太坊智能合约一样。智能合约可以是公开的（即，对于给定的Quorum网络中的所有参与者可见和可执行）或者对于一个或多个网络参与者是私有的。但请注意，Quorum不会引入新的合约类型。相反，与[交易](https://github.com/jpmorganchase/quorum/wiki/Transaction-Processing)类似，公开和私有合约的概念只是名义上的。

### 创建公开交易/合约

为了让交易/智能合约在给定Quorum网络上的所有参与者都能查看和执行，只需将以太坊交易发送到网络（如果您希望交易创建合约，则将参数`to`留空）。

有关调用`sendTransaction`的详细信息，请参阅[Quorum API](https://github.com/jpmorganchase/quorum/blob/master/docs/api.md#privacy-apis)页面，其中包括对标准以太坊调用的一些修改。

> 注意：请参阅下面的合约设计注意事项部分，了解有关创建Quorum合约的重要事项

### 创建私有交易/合约

为了使交易/智能合约对Quorum网络中的参与者的子集是私密的，发送标准以太坊交易，但将消息上的参数`privateFor`设置为可以查看或执行交易或合约代码的参与者（可能有多个）的公钥。

下面的示例JSON消息：

```
'{"jsonrpc":"2.0","method":"eth_sendTransaction","params":[{"from": $FROM_AC, "to": $TO_AC, "data": $CODEHASH, "privateFor": ["$PUBKEY1,PUBKEY2"]}],"id":$ID}'
```

有关调用的详细信息，请参阅[Quorum API](https://github.com/jpmorganchase/quorum/blob/master/docs/api.md#privacy-apis)页面`sendTransaction`，其中包括对标准以太坊调用的一些修改。

> 注意：请参阅下面的合约设计注意事项部分，了解有关创建Quorum合约的重要事项

### Quorum合约设计注意事项

1. *私有合约不能更新公开合约。* 这是因为不是所有的参与者都能够执行私有合约，所以如果该合约可以更新公开合约，那么每个参与者最终将以公开合约的不同状态结束。
2. *一旦合约公布后，它就不能再变为私有。* 如果您确实需要制作公开合约，则需要从区块链中删除旧合约，并创建新的私有合约。

## 建立一个授权的网络

通过在节点启动期间添`--permissioned`加标志作为命令行参数，可以在单个节点级别启用网络权限。如果添加了标志，则节点在*<data-dir>*文件夹中查找名为*permissioned-nodes.json*的文件 。

该*permissioned-nodes.json*文件包含节点标识符的列表（enode://remotekey@ip:port），这个特定的节点将接受传入连接，并允许传出的连接。

如果`--permissioned`标志已设置但*permissioned-nodes.json*文件为空或者不存在于节点的*<data-dir>*文件夹中，则该节点将启动，但不会连接到任何其他节点，也不会接受任何来自其他节点的传入连接请求。无论是哪种情况，都会看到错误记录。

该`--permissioned`标志位于杂项选项列表下：

```
$ geth --help
  ( truncated output )
  MISCELLANEOUS OPTIONS:
  --permissioned          If enabled, the node will allow only a defined list of nodes to connect

```

> 注意：将网络授权给单个节点具有明显的缺点。将权限移至基于智能合约的模型以减轻这种影响，这一点在[产品路线图上](https://github.com/jpmorganchase/quorum/wiki/Product-Roadmap)。

查看有关如何在启用权限的情况下运行节点的[权限示例](https://github.com/jpmorganchase/quorum-examples/tree/master/examples/permissions)，或者查看下面的设置说明。

### 启用权限的步骤：

1. 在*<data-dir>*文件夹中创建一个名为*permissioned-nodes.json*的文件，确保它的JSON格式正确。

2. 使用您正在设置/连接到的Quorum网络上的节点的enode ID填充文件。

3. 用`--permissioned`命令行标志启动你的节点。

*permissioned-nodes.json*文件的格式如下所示：

```
[ 
"enode://remoteky1@ip1:port1",  
"enode://remoteky1@ip2:port2",  
"enode://remoteky1@ip3:port3",  
]  

```

例如（为清晰起见，节点id被截断）：

```
[
 "enode://8475a01f22a1f48116dc1f0d22ecaaaf77e[::]:30301", 
 "enode://b5660501f496e60e59ded734a889c97b7da[::]:30302",
 "enode://54bd7ff4bd971fb80493cf4706455395917[::]:30303"
]

```

以上将确保此节点只能接受接入/发出此白名单中3个节点的传入/传出连接。

### 添加新节点：

任何添加到*permissioned-nodes.json*文件的文件将在进行后续的传入/传出请求时被服务器动态拾取。节点不需要重新启动以使更改生效。

### 删除现有节点：

从*permissioned-nodes.json*文件中删除现有的连接节点不会立即删除那些现有的连接节点。但是，如果连接由于任何原因而被丢弃，并且随后的连接请求将从被删除的节点ID中产生，它将作为新请求的一部分被拒绝。

> 注意：允许动态节点删除位于[产品路线图中](https://github.com/jpmorganchase/quorum/wiki/Product-Roadmap)。

## Quorum API

请参阅[Quorum API](https://github.com/jpmorganchase/quorum/blob/master/docs/api.md#quorumchain-apis)页面以获取有关致电和询问`BlockVoting`合约的详细信息。

## 使用ZSL

JP摩根和Zcash团队合作创建了Quorum的ZSL概念验证（POC）实施，该实施使用ZSL启用公开智能合约（z-contracts）发布数字资产。我们将这种数字资产称为“z令牌”。Z币可以屏蔽公众的视野并私下交易。证明已执行屏蔽交易可以呈现给私有合约，从而允许私有合约更新其状态以响应使用公开z合约执行的屏蔽交易。

Constellation的私有合约与ZSL的z-合约的这种组合允许私有合约产生的义务通过使用z-令牌的屏蔽转移来解决，同时保持完全的隐私和机密性。

有关更多信息，请参阅wiki上的[ZSL](https://github.com/jpmorganchase/quorum/wiki/ZSL)页面。