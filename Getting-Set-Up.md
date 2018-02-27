## 设置概述和快速入门

使用Quorum要求安装、配置和运行Quorum节点和Constellation服务器（请参阅下面的构建/安装说明）。手动设置Quorum（包括密钥生成、生成区块和Constellation配置）的步骤概述即将推出，但现在最好的方式是使用已经可用的Vagrant环境来运行[Quorum示例](https://github.com/jpmorganchase/quorum-examples)，如[快速入门](https://github.com/jpmorganchase/quorum#quickstart)中所述主要自述文件的一节。Vagrant环境会在几分钟内自动设置一个准备开发使用的测试Quorum网络，如果您想要开始使用Quorum，则建议您采用这种方法。如果您不想使用Quorum示例方法，而是想手动设置Quorum，请参阅下面的内容（注意：本文档为Work In Progress）

## 从源构建Quorum节点

克隆存储库并构建源代码：

```
git clone https://github.com/jpmorganchase/quorum.git
cd quorum
make all
```

二进制文件被放置在`$REPO_ROOT/build/bin`。把该文件夹放到PATH中，以便`geth`和`bootnode`容易可调用，或把这些二进制文件复制到已经在PATH的文件夹，例如`/usr/local/bin`。

添加PATH的简单方法是添加`PATH=$PATH:/path/to/repository/build/bin`到您的文件`~/.bashrc`或`~/.bash_aliases`文件中。

运行测试：

```
make test
```

## 安装Constellation

[在这里](https://github.com/jpmorganchase/constellation/releases)为您的平台[下载包](https://github.com/jpmorganchase/constellation/releases)，并将提取的二进制文件放置在PATH的某处，例如`/usr/local/bin`。