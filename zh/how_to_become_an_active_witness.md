# 如何成为见证人节点说明文档

本文档介绍了如何在公信链网络中成为一个见证人。

## 流程简介

1. 创建一个钱包，并启动见证人节点
2. 导入账户和资金
3. 将账户升级为终身会员\(2000GXC\)
4. 注册成为新的见证人\(1000GXC\)
5. 为新的见证人投票\(10GXC\)
6. 添加新的见证人，运行见证人节点

### 1.创建一个钱包，并启动见证人节点

部署推荐使用 Ubuntu 14.04 LTS系统。要保证系统正常运行，需要保证服务器系统时间正确， 推荐安装 NTP 服务端，方法是

```
sudo apt-get install ntp
```

选择其中一个下载即可。

| 平台 | 下载地址 |
| :--- | :--- |
| github | [https://github.com/gxchain/gxb-release/releases/download/v1.0.0/gxb\_1.0.0.tar.gz](https://github.com/gxchain/gxb-release/releases/download/v1.0.0/gxb_1.0.0.tar.gz) |
| 阿里云 | [http://gxb-package.oss-cn-hangzhou.aliyuncs.com/gxb\_1.0.0.tar.gz](http://gxb-package.oss-cn-hangzhou.aliyuncs.com/gxb_1.0.0.tar.gz) |

解压程序，将程序放置你的deploy目录，然后执行命令：

```
tar zxvf gxb_1.0.0.tar.gz
```

进入gxb目录，启动公信宝见证节点witness\_node

```
./programs/witness_node/witness_node --data-dir=trusted_node \
--rpc-endpoint=127.0.0.1:28090 --p2p-endpoint=0.0.0.0:6789   \
--log-file
```

可使用--help 来查看命令参数

其中--data-dir指定区块数据存储路径

--rpc-endpoint指定rpc服务地址和端口\(端口可修改\)，127.0.0.1限定本地访问rpc服务，若不限定本地访问，可指定0.0.0.0

--p2p-endpoint=0.0.0.0:6789 用于连接p2p网络，端口6789不可修改

--log-file 输出日志文件，若无此参数，日志输出到控制台

&表示程序后台运行

完全同步区块，大约需要10分钟。通过后台日志文件witness\_node\_data\_dir/logs/witness.log可查看区块同步进度，访问[公信宝区块浏览器](https://block.gxb.io/)查看最新区块。区块同步完成后，可以运行命令行钱包。

#### 运行命令行钱包cli\_wallet

命令行钱包cli\_wallet连接witness\_node，调用witness通过28090提供的websocket服务。

```
./programs/cli_wallet/cli_wallet -s ws://127.0.0.1:28090 \
--enable-rpc-log -r 0.0.0.0:8091 --data-dir=trusted_node
```

若需要后台运行，可加 -d &

其中-s指定连接witness\_node

--enable-rpc-log输出rpc日志文件

-r指定rpc服务的地址和端口

在使用钱包之前，需要设置钱包密码并解锁\(注意：你设置的钱包密码，会显示在终端\)：

```
new >>> set_password <my_password>
locked >>> unlock <my_password>
unlocked >>>
```

电子钱包的创建完成

### 2.导入账户和资金

将账户名称（所有者密钥）和包含密钥的余额导入钱包。

```
unlocked >>> import_key <accountname> <owner wif key> true
unlocked >>> import_balance <accountname> [<balance wif key>] true
[a transaction in json format]
unlocked >>> list_my_accounts
[{
"id": "1.2.15",
...
"name": <accountname>,
...
]
unlocked >>> list_account_balances <accountname>
XXXXXXX GXC
```

### 3.将账户升级为终身会员（费用为2000GXC, 会动态调整）

```
unlocked >>> upgrade_account <accountname> true
[a transaction in json format]
```

### 4.注册成为新的见证人（费用为1000GXC, 会动态调整）

下面创建一个可以投票的见证对象：

```
unlocked >>> create_witness <accountname> "url-to-proposal" true
{
  "ref_block_num": 139,
  "ref_block_prefix": 3692461913,
  "relative_expiration": 3,
  "operations": [[
  21,{
    "fee": {
      "amount": 0,
      "asset_id": "1.3.0"
    },
    "witness_account": "1.2.16",
    "url": "url-to-proposal",
    "block_signing_key": "PUBLIC KEY",
    "initial_secret": "00000000000000000000000000000000000000000000000000000000"
  }
]
  ],
  "signatures": [
  "1f2ad5597af2ac4bf7a50f1eef2db49c9c0f7616718776624c2c09a2dd72a0c53a26e8c2bc928f783624c4632924330fc03f08345c8f40b9790efa2e4157184a37"
  ]
}
```

备注：“url-to-proposal” 可以为空，用于在区块中记录见证人。客户可以在显示证人名单时看到。

### 5.为新的见证人投票（10GXC）

用轻钱包由股东对新的见证人进行投票，并等到下一个维护间隔，即可生效。

### 6.添加新的见证人，运行见证人节点

使用见证人对象`get_witness`并注意两件事情。该`id`显示在`get_global_properties`接口中的活跃见证人中，我们将需要使用`witness_node`命令行来产生区块，并用`signing_key`可以用来查找对应的私钥。

运行`dump_private_keys`它列出公钥私钥对来查找私钥。

警告：`dump_private_keys`将在终端上不加密地显示密钥，不要让别人窥视。

```
unlocked >>> get_witness <accountname>
{
  [...]
  "id": "1.6.10",
  "signing_key": "GXC73Zyj56MHUEiCbWfhfJWjXAUJafGUXmwGeciFxprU5QEv9mhMU",
  [...]
}
```

`id`和`signing_key`是两个重要的参数，通过这两个参数获得签名密钥的私钥：

```
unlocked >>> dump_private_keys
[[
  ...
  ],[
"GXC73Zyj56MHUEiCbWfhfJWjXAUJafGUXmwGeciFxprU5QEv9mhMU",//signing_key
"5Jainounrsmja4JYsgEYDQxpNYmMj98FRVSPhz2R7Pg8yaZh9Ks"//private_key
  ]
]
```

现在需要开始运行，所以关闭钱包（ctrl-c），并关闭证人（ctrl-c），并再次运行见证人节点。

```
./programs/witness_node/witness_node --data-dir=trusted_node \ 
--rpc-endpoint=127.0.0.1:28090 --p2p-endpoint=0.0.0.0:6789 \
--log-file -w '"1.6.10"' \
--private-key '["GXC73Zyj56MHUEiCbWfhfJWjXAUJafGUXmwGeciFxprU5QEv9mhMU", \
"5Jainounrsmja4JYsgEYDQxpNYmMj98FRVSPhz2R7Pg8yaZh9Ks"]'
```

或者，也可以将下面这一行添加到config.ini中：

```
witness-id = "1.6.10"
private-key = ["GXC73Zyj56MHUEiCbWfhfJWjXAUJafGUXmwGeciFxprU5QEv9mhMU",\
"5Jainounrsmja4JYsgEYDQxpNYmMj98FRVSPhz2R7Pg8yaZh9Ks"]
```

现在可以看到运行界面中显示见证人签名的区块：

```
Witness 1.6.10 production slot has arrived; generating a block now...
Generated block #367 with timestamp 2017-08-05T20:46:30 at time 2017-08-05T20:46:30
```



