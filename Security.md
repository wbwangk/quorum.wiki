## 网络权限

网络权限这一功能控制哪些节点可以连接到给定节点，以及给定节点可以连接到哪些节点。目前，它只能在单节点级别管理，通过命令行标志`--permissioned`在节点启动时设置。

如果该`--permissioned`标志已设置，则节点将查找名为*<data-dir> /permissioned-nodes.json的文件*。此文件包含一个节点白名单，指出此节点可以接受哪些节点的连接，以及可以连接到哪些节点。因此，启用权限后，只有*permissioned-nodes.json*文件中列出的节点成为网络的一部分。如果该`--permissioned`标志被指定，但没有节点被添加到*permissioned-nodes.json*文件，则该节点既不能连接到任何节点，也不能接受任何传入的连接。

*permissioned-nodes.json*文件遵循以下模板，其类似于*static-nodes.json*(用于指出给定节点始终连接到的节点列表)：

```
[ 
"enode://remoteky1@ip1:port1",
"enode://remoteky1@ip2:port2",
"enode://remoteky1@ip3:port3", 
]

```

示例文件:(节点id为了清晰起见被截断）

```
[ 
  "enode://6598638ac5b15ee386210156a43f565fa8c485924894e2f3a967207c047470@127.0.0.1:30300",
]

```

> 注意：在当前实现中，每个节点都有自己的*permissioned-nodes.json*文件副本。在这种情况下，如果不同节点具有不同的远程密钥列表，则每个节点可能有不同的授权节点列表 - 这可能会产生不利影响。在将来的版本中，授权的节点列表将从*permissioned-nodes.json*文件移动到智能合约，从而确保所有节点将使用一个全局链上列表来验证网络连接。有关进一步计划的增强功能，请参阅[产品路线图](https://github.com/jpmorganchase/quorum/wiki/Product-Roadmap)。

## Enclave加密技术

Enclave使用xsalsa20poly1305（有效载荷容器）和curve25519xsalsa20poly1305（收件箱）加密由交易管理器发送给它的有效载荷。每个有效载荷加密产生一个有效载荷容器，以及N个收件箱，其中N是交易参数`privateFor`中指定的接收者数量。

- 有效载荷容器包含用对称密钥和随机数加密的有效载荷
- 收件箱是使用随机数对收件人公钥进行加密的有效负载容器的主密钥。（请注意，这基本上是PGP的工作原理，但使用[NaCl](https://nacl.cr.yp.to/)加密原语。）

我们目前手动定义所有公钥白名单，并且不会自动轮换密钥，但是通过允许交易对手一次公布多个密钥，该系统可以轻松支持轮换。[产品路线图中包含了](https://github.com/jpmorganchase/quorum/wiki/Product-Roadmap)使其无缝和自动的工具。我们目前还没有PKI系统，但只是随机生成手动添加到白名单中的密钥（例如，区块链上的授权对手的注册表）。该过程目前用于运营商生成密钥对，然后将公钥添加到手动白名单。

## 私钥存储算法

以下步骤详细介绍了用于管理私钥的技术：

1. 给定一个密码P
2. 生成随机的Argon2i随机数
3. 生成随机NaCl密码箱随机数
4. 使用Argon2i（和Argon2i随机数）将P拉伸成一个32字节的主密钥（MK）
5. 使用secretbox随机数和Argon2i拉伸的MK加密secretbox中的私钥

