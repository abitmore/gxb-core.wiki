# GXChain资产钱包交易所接入文档

## 一、 介绍

公信宝\(GXB\)钱包类资产\(GXChain上发行的所有资产\)的对接方式和比特股\(BTS\)一样，需要运行以下两个程序：见证节点 witness\_node 和命令行钱包 cli\_wallet。

witness\_node 通过 P2P 方式连接到公信链网络，从网络接收最新区块，向网络广播本地签署的交易包。

cli\_wallet 通过 websocket 方式连接到 witness\_node， 管理钱包文件； 提供交易签名功能，签名后通过 witness\_node 向外广播； 通过 http rpc 的方式提供 API 供其他程序调用。

## 二、 软硬件需求

**操作系统**：  Ubuntu 14.04 LTS 64位系统，内核版本4.4.0-63-generic 以上。

**硬件**： 内存 8GB+，硬盘100GB+。

**依赖**：安装 NTP 服务：

```bash
sudo apt-get install ntp
```

## 三、 部署和启动程序

### 1. 安装包下载

选择其中一个下载即可。

| 平台 | 下载地址 |
| :--- | :--- |
| github | [https://github.com/gxchain/gxb-core/releases/download/1.0.180619/gxb\_1.0.180619.tar.gz](https://github.com/gxchain/gxb-core/releases/download/1.0.180619/gxb_1.0.180619.tar.gz) |
| 阿里云 | [http://gxb-package.oss-cn-hangzhou.aliyuncs.com/gxb-core/gxb\_1.0.180619.tar.gz](http://gxb-package.oss-cn-hangzhou.aliyuncs.com/gxb-core/gxb_1.0.180619.tar.gz) |

### 2. 解压程序

将程序放置你的deploy目录，然后执行命令：

```bash
tar zxvf gxb_1.0.180619.tar.gz
```

### 3. 启动见证节点witness\_node， 同步数据

进入gxb目录，启动公信宝见证节点witness\_node

```bash
./programs/witness_node/witness_node --data-dir=trusted_node --rpc-endpoint="127.0.0.1:28090" \
--p2p-endpoint="0.0.0.0:6789" --log-file --track-account "\"1.2.2999\""  \
--partial-operations=true --data-transaction-lifetime=1  &
```

witness\_node主要参数介绍如下：

```
# 数据及配置文件的目录
--data-dir=trusted_node

# 内存中只跟踪指定帐户的交易历史，该选项可传入多次，跟踪多个帐户
# 请将1.2.2999 替换成交易所的账户数字 ID（在轻钱包账户页面里，账号头像下面会显示一个数字）
--track-account "\"1.2.2999\"" 

# rpc服务侦听地址及端口(端口可修改)，127.0.0.1限定本地访问rpc服务，若不限定本地访问，可指定0.0.0.0
--rpc-endpoint=127.0.0.1:28090

# 用于连接p2p网络
--p2p-endpoint=0.0.0.0:6789 

```

**目前全节点程序占用内存20GB+，运行时务必带上--track-account account\_id\(此处为1.2.x格式的帐户id\)、--partial-operations=true和--data-transaction-lifetime=1 参数，内存中只保存交易所帐户的交易历史，内存可以控制在4GB。**

```
# 请将1.2.2999 替换成交易所的账户数字 ID ,"1.2."表示类型是账户
--track-account="\"1.2.2999\""
--partial-operations=true
```

完全同步区块需要6小时左右。通过后台日志文件```tail -f trusted\_node/logs/witness.log```可查看区块同步进度, 如果在正常同步区块，日志信息大致是这样的：
```
root@iZbp1biztyjfqwug9wq9fpZ:~/opt/gxb# tail -f trusted_node/logs/witness.log
2018-06-28T03:43:03 th_a:invoke handle_block         handle_block ] Got block: #10731531 time: 2018-06-28T03:43:03 latency: 60 ms from: miner11  irreversible: 10731513 (-18)			application.cpp:489
2018-06-28T03:43:06 th_a:invoke handle_block         handle_block ] Got block: #10731532 time: 2018-06-28T03:43:06 latency: 16 ms from: taffy  irreversible: 10731515 (-17)			application.cpp:489
2018-06-28T03:43:09 th_a:invoke handle_block         handle_block ] Got block: #10731533 time: 2018-06-28T03:43:09 latency: 49 ms from: david12  irreversible: 10731515 (-18)			application.cpp:489
2018-06-28T03:43:12 th_a:invoke handle_block         handle_block ] Got block: #10731534 time: 2018-06-28T03:43:12 latency: 42 ms from: miner6  irreversible: 10731516 (-18)			application.cpp:489
2018-06-28T03:43:15 th_a:invoke handle_block         handle_block ] Got block: #10731535 time: 2018-06-28T03:43:15 latency: 10 ms from: sakura  irreversible: 10731516 (-19)			application.cpp:489
2018-06-28T03:43:18 th_a:invoke handle_block         handle_block ] Got block: #10731536 time: 2018-06-28T03:43:18 latency: 57 ms from: miner9  irreversible: 10731517 (-19)			application.cpp:489
2018-06-28T03:43:21 th_a:invoke handle_block         handle_block ] Got block: #10731537 time: 2018-06-28T03:43:21 latency: 56 ms from: robin-green  irreversible: 10731517 (-20)			application.cpp:489
2018-06-28T03:43:24 th_a:invoke handle_block         handle_block ] Got block: #10731538 time: 2018-06-28T03:43:24 latency: 17 ms from: kairos  irreversible: 10731522 (-16)			application.cpp:489
2018-06-28T03:43:27 th_a:invoke handle_block         handle_block ] Got block: #10731539 time: 2018-06-28T03:43:27 latency: 21 ms from: dennis1  irreversible: 10731524 (-15)			application.cpp:489
2018-06-28T03:43:30 th_a:invoke handle_block         handle_block ] Got block: #10731540 time: 2018-06-28T03:43:30 latency: 17 ms from: aaron  irreversible: 10731524 (-16)			application.cpp:489
2018-06-28T03:43:33 th_a:invoke handle_block         handle_block ] Got block: #10731541 time: 2018-06-28T03:43:33 latency: 23 ms from: caitlin  irreversible: 10731526 (-15)			application.cpp:489
```

### 4. 运行命令行钱包cli\_wallet

命令行钱包cli\_wallet连接witness\_node:

```bash
./programs/cli_wallet/cli_wallet -s ws://127.0.0.1:28090 \
--enable-rpc-log -r 127.0.0.1:8091 --data-dir=trusted_node
```

首先需要为钱包设置一个钱包密码\(这个密码是本地的，用来解锁钱包\)：

```
new >>> set_password my_password
# 执行成功后会显示:
locked >>>
# 然后解锁钱包:
locked >>> unlock my_password
# 解锁成功会显示：
unlocked >>>
```

使用 info 命令可以查看当前区块同步情况

```
unlocked >>> info
info
{
  "head_block_num": 3913758,
  "head_block_id": "003bb81eec2abfdb2cf58ffdf4dd547ea190530e",
  "head_block_age": "3 seconds old",
  "next_maintenance_time": "0 second ago",
  "chain_id": "4f7d07969c446f8342033acb3ab2ae5044cbe0fde93db02de75bd17fa8fd84b8",
  "participation": "100.00000000000000000",
  ...
 }
 # head_block_age表示最新的区块时间，系统每3秒出一块
```


更多cli\_wallet接口，可以查看[wallet api说明文档](https://doc.gxb.io/core/ming-ling-xing-qian-bao-cli-wallet-api-shuo-ming.html)。


### 5. 设置命令行钱包cli\_wallet, 导入帐户活跃权限私钥

如果你还没有帐户，有两种方式创建公信宝钱包帐户

##### (1) 需要先下载公信宝轻钱包，或者访问在线钱包，注册帐号\(记得备份，保存好私钥\)。

| 公信宝轻钱包下载地址 | [https://www.gxb.io/\#downLoad](https://www.gxb.io/#downLoad) |
| :--- | :--- |
| 在线钱包地址 | [https://wallet.gxb.io](https://wallet.gxb.io) |

关于私钥和如何使用公信宝钱包，参考 [公信宝轻钱包使用手册](https://www.gxb.io/download/公信宝钱包使用操作说明.pdf)

##### (2) 调用水龙头接口，创建帐户
使用如下命令，创建一个钱包帐户：
```
# owner_key， active_key 和memo_key分别 是帐户仅限、活跃权限和备注仅限的公钥，可以相同
# name是要注册的帐户名，建议帐户名包含数字或下划线
curl 'https://opengateway.gxb.io/account/register' -H 'Content-type: application/json' -H 'Accept: application/json' -d '{"account":{"name":"gxb123","owner_key":"GXC5wQ4RtjouyobBV57vTx7boBj4Kt3BUxZEMsUD3TU369d3C9DqZ","active_key":"GXC7cPVyB9F1Pfiaaxw4nY3xKADo5993hEsTjFs294LKwhqsUrFZs","memo_key":"GXC7cPVyB9F1Pfiaaxw4nY3xKADo5993hEsTjFs294LKwhqsUrFZs","refcode":null,"referrer":null}}'
```

公私钥对可以在cli_wallet中使用```suggest_brain_key``` 命令生成。

在命令行钱包执行命令：

```
// 导入帐户的活跃权限私钥
// 执行该命令后，私钥会加密保存在当前目录下的wallet.json文件中，此文件可作为钱包备份
unlocked >>> import_key account_name wif_key true
```

**[注意] 新创建的帐户，需要等区块同步完成后，才能够导入帐户私钥。**


```
// 列出钱包已导入的帐户
unlocked >>> list_my_accounts
```

```
// 查看帐户信息
unlocked >>> get_account account_name
```

```
// 根据帐户名，查询帐户id
unlocked >>> get_account_id account_name
```

```
// 查看帐户余额
// list_account_balances 命令会列出GXChain上所有资产的余额
unlocked >>> list_account_balances account_name
```

```
// 转帐(需要帐户有余额)
// 其中GXS代表GXS资产
// transfer3 <from帐户> <to帐户> <转帐数量>  <转帐资产> <转账备注>  <手续费资产>  true
// transfer3的倒第2个参数，表示使用什么资产支付记帐手续费
unlocked >>> transfer3 from_account to_account 100 GXS "" GXS true
```

```
// 查询最新区块高度， 其中返回结果中head_block_number即最新区块高度， last_irreversible_block_num为最大的不可逆区块高度
unlocked >>> get_dynamic_global_properties
```

```
// 查询区块信息，查询时指定区块号
unlocked >>> get_block 881577
```

```
// 根据资产名字，查询资产信息，其中返回的id表示资产id
locked >>> get_asset GXS
```

```
// 解密备注信息
unlocked >>> read_memo {"from":"GXC7KaX3ANpuENYHtqE5yeH8dHWPiv6HvqyCLhDWH7fow9i6Pm2q9","to":"GXC5Rtb4tTSVkweDefg9c8usmtsieFuWtYvTJyqgAwNFPjJTa21YN","nonce":"391619553965998","message":"64b5bd04cd6b774723fc7374fc87f970"}
```

转帐命令行接口transfer3， 其中transfer3执行成功后，返回当前transaction的id

### 6. 后台运行cli\_wallet

在导入钱包私钥完成后，ctrl + c退出，此时会生成本地的钱包文件wallet.json，文件中保存了导入帐户信息、加密的私钥和server地址等信息，cli\_wallet重新启动时会加载wallet.json文件。

重新启动cli\_wallet，启动时带上参数 -d &， 以daemon模式运行，如下：

```
nohup ./programs/cli_wallet/cli_wallet -s ws://127.0.0.1:28090 \
--enable-rpc-log -r 127.0.0.1:8091 -d >>wallet.out 2>1 &
```

上述命令启动后，需要再多敲一次回车，然后在shell中输入exit来退出终端。相关的控制台输出被重定向到wallet.out文件。


## 四、 查询账户的交易历史， 监听用户充值

#### 1. 用户向交易所充值

1. 使用公信宝钱包转帐，每一笔交易都可以带一个备注\(又称memo\)，备注是加密的，只有转帐双方才能解密查看。
2. 交易所可以为每个注册用户分配一个唯一的备注\(比如可以使用帐户名、手机号、user id等\)，备注长度和内容无限制。
3. 用户向交易所的公信包钱包帐户转帐，带上自己的备注。
4. GXChain上发行的资产，资产名字和资产ID是唯一的。比如GXC的资产ID是1.3.0， GXS的资产ID是1.3.1。可以使用cli_wallet的`get_asset`接口查询资产ID。
5. 交易所通过扫描自己帐户的交易历史，根据转帐的备注，处理用户充值。
6. 已经处理过的交易历史，记录下对应的txID，避免重复入帐
7. 对于备注为空以及未成功入帐的交易历史，记录下txID，便是后续人工处理工单。

#### 2. 根据区块高度遍历区块，解析交易所账户的转帐交易历史，并获取交易的txID

### 具体步骤如下：

#### 1. 指定区块高度，获取区块:
根据区块高度，获取区块内容，解析区块中operation id为0 (0代表转帐)的operation。
###### request：

```js
// unlock解锁钱包，其中my_password为解锁密码
curl --data '{"jsonrpc": "2.0", "method": "get_block", "params": ["10602358"], "id": 1}' http://127.0.0.1:8091/rpc
```
###### response：
```
{
  "id": 1,
  "jsonrpc": "2.0",
  "result": {
    "previous": "00a1c775ed3178dc83bcfc5d698f26f9688a8759",
    "timestamp": "2018-06-23T14:24:45",
    "witness": "1.6.30",
    "transaction_merkle_root": "70354884ed98afe396c0f1fb5ad26ae76c5b53e4",
    "extensions": [],
    "witness_signature": "203b89b24cafd0ffb5c84c639e82cbd2cc92f81c27c2d2985e29c926c59b5e985d404d000e2174b7b892ebef5d226680362e4f3f4c62e4792eb859c9cf4172efd0",
    "transactions": [{
      "ref_block_num": 51060,
      "ref_block_prefix": 785119745,
      "expiration": "2018-06-23T14:28:04",
      "operations": [
        [0, {                             // operation id为0的，表示转帐
          "fee": {              // 矿工费
            "amount": 1180,
            "asset_id": "1.3.1"
          },
          "from": "1.2.688063", // 转出方帐户id
          "to": "1.2.748971",   // 接收方帐户id
          "amount": {           // 转帐数量
            "amount": 536600,   // 转帐数量，区块上的数量是放大的，需要除以10万，实际转帐数量为: 536600 / 100000 = 5.36600
            "asset_id": "1.3.1" // 转帐的资产id， 其中1.3.1表示GXS;  可以使用cli_wallet的get_symbol方法获取资产id
          },
          "memo": {             // 转帐的备注(memo) ，区块上是加密的，需要调用cli_wallet解密(只有转帐双方才可以解密)
            "from": "GXC7KaX3ANpuENYHtqE5yeH8dHWPiv6HvqyCLhDWH7fow9i6Pm2q9",
            "to": "GXC5Rtb4tTSVkweDefg9c8usmtsieFuWtYvTJyqgAwNFPjJTa21YN",
            "nonce": "391619553965998",
            "message": "64b5bd04cd6b774723fc7374fc87f970"
          },
          "extensions": []
        }]
      ],
      "extensions": [],
      "signatures": ["1f707f1385db9fa37809cfd2b4bdb667d3ef40440b4c3c9f15ecdc1c1decda3f7126a54a6ae5312630be467768f6282a8a112829001501ce160aa2f1b78d428153"],
      "operation_results": [
        [0, {}]
      ]
    }, {
      "ref_block_num": 51061,
      "ref_block_prefix": 3698864621,
      "expiration": "2018-06-23T14:25:46",
      "operations": [
        [73, {
          "proxy_memo": "QmRmU4teSRpPSMcr7x7yL4PWLBAhMwk7wQek1myXyab7aJ",
          "fee": {
            "amount": 100,
            "asset_id": "1.3.5"
          },
          "request_params": {
            "from": "1.2.3865",
            "to": "1.2.3244",
            "proxy_account": "1.2.693712",
            "amount": {
              "amount": 100000,
              "asset_id": "1.3.5"
            },
            "percentage": 1000,
            "memo": "30d0f933c2d8a21903066698e09f38f6",
            "expiration": "2018-06-23T14:54:44",
            "signatures": ["1f17fbddd8ca6bd86f8e4a3b942720fe5147e1d4a3862f5573b88585ac204611606dc616844db742d5d5f0cbaade5069244c1289b5798fc4c0c9e08c57ab24004a"]
          },
          "extensions": []
        }]
      ],
      "extensions": [],
      "signatures": ["2074388080f972f99e82cc7b0e5d5ccea18d16ba1fd4c5160ca9b5fb22b7b1ea28452631b23bc632899ae7d5922398c43fceea2a8458ae2734085f5425d5b40652"],
      "operation_results": [
        [0, {}]
      ]
    }],
    "block_id": "00a1c776fb947e39847c6dda3295cd66c85cca12",
    "signing_key": "GXC7VGmW2v1b6am1et5ruGyGRi7kVmXvRGHa8nanB9GQJ2zyQiZDV",
    "transaction_ids": [                         // 交易的txID，和上面的transactions顺序一一对应
    "4814a59dc1b3cf02b81985d0db138d3b92108565",
    "47d8b4249ffce052cf8a57568002393ab84a3b8a"
    ]
  }
}
```

#### 2. 解锁钱包:

###### request：

```js
// unlock解锁钱包，其中my_password为解锁密码
curl --data '{"jsonrpc": "2.0", "method": "unlock", "params": ["my_password"], "id": 1}' http://127.0.0.1:8091/rpc
```

解锁成功，返回：

```js
{"id":1,"jsonrpc":"2.0","result":null}
```

#### 3. 调用钱包的`read_memo`接口， 解密备注(memo）:

若没有调用unlock解锁钱包，则查询出的转帐交易memo是无法解密的。此处，只有交易双方才能解密memo。

###### request:

```js
curl --data '{"jsonrpc": "2.0", "method": "read_memo", "params": [{"from":"GXC7KaX3ANpuENYHtqE5yeH8dHWPiv6HvqyCLhDWH7fow9i6Pm2q9","to":"GXC5Rtb4tTSVkweDefg9c8usmtsieFuWtYvTJyqgAwNFPjJTa21YN","nonce":"391619553965998","message":"64b5bd04cd6b774723fc7374fc87f970"}], "id": 1}' http://127.0.0.1:8091/rpc
```

###### response:

```js
{"id":1,"jsonrpc":"2.0","result":"1abdfafdsfsf"}
```

#### 最大不可逆区块高度

调用cli\_wallet的`get_dynamic_global_properties`接口，查看当前最大不可逆区块高度\(也即最大的不可回退区块高度\)。
小于此区块高度的区块，其包含的交易都是已经被确认不可回退的，即是最终被确认的。


```js
curl --data '{"jsonrpc": "2.0", "method": "get_dynamic_global_properties", "params": [], "id": 1}' http://127.0.0.1:8091/rpc
```

返回结果：

```js
{
  "id": 1,
  "result": {
    "id": "2.1.0",
    "head_block_number": 1724515, // 当前最大区块号(区块高度)
    "head_block_id": "001a506300f6717c3e99b6d8d89b264d94f1793c",
    "time": "2017-08-16T14:51:53",
    "current_witness": "1.6.2",
    "next_maintenance_time": "2017-08-16T15:00:00",
    "last_budget_time": "2017-08-16T14:50:00",
    "witness_budget": 0,
    "accounts_registered_this_interval": 0,
    "recently_missed_count": 1,
    "current_aslot": 2426557,
    "recent_slots_filled": "326968992855967788277935148493325729655",
    "dynamic_flags": 0,
    "last_irreversible_block_num": 1724507   // 最大的不可回退区块号(区块高度)为1724507
  }
}
```

## 五、常见问题

1. **区块同步时报错**

   观察后台日志文件`trusted_node/logs/witness.log`,  如果日志持续报错，如`"unlinkable block", "block does not link to known chain"`，这是区块同步出错了。

   解决方法：

   1. 区块同步异常，有可能本地的区块链文件坏掉了。需要停止witness\_node程序，然后删除trusted\_node， 重新启动witness\_node。

   2. 或者不需要删除trusted\_node目录，启动命令加上参数`--resync-blockchain`， 会重新同步区块。

2. **如何正常关闭witness\_node**

   1. 如果witness\_node没有后台运行，则执行一次Ctrl + C,  然后等待程序保存内存数据后自动退出。
   2. 如果witness\_node运行在后台， 执行`kill -s SIGINT $(pgrep witness_node)`，等待程序保存内存数据后自动退出。不能使用kill -9， 否则下次启动会重建索引，启动比较慢。

3. witness\_node重启以后，需要重新启动cli\_wallet。因为cli\_wallet后台运行时，不会自动退出。关闭cli\_wallet的方法：执行  
   `kill -s SIGINT $(pgrep cli_wallet)`

4. 如果异常退出，则重新启动时，很可能需要重建索引，启动比较慢。如果 witness\_node 出现异常，一般先尝试带--replay-blockchain 参数重启，即手工触发重建索引。

5. witness\_node重启后，需要重启cli\_wallet。如果cli\_wallet是后台运行的，cli\_wallet不会因witness\_node退出而自动退出，也需要重启。

6. **cli\_wallet进程偶尔退出问题**

   如果遇到cli\_wallet后台运行一段时间后退出的情况，可能的原因是终端掉线，建议后台运行成功后，关闭当前终端。或者在启动命令行之前加上nohup:

```
nohup ./programs/cli_wallet/cli_wallet -s ws://127.0.0.1:28090  --enable-rpc-log -r 127.0.0.1:8091 -d >>wallet.out 2>1 &
```

## 六、注意事项

1. 用户充值。每笔转账可以带一个备注\(memo\)，交易所通过这个备注来区分是哪个用户的充值。具体备注与交易所用户关联关系，请交易所自行设定。备注是加密的，只有转帐双方才可以解密。
2. 转帐手续费问题。转帐的手续费由2部分组成：基本手续费 + memo费用，其中基本手续费为0.01GXS, memo费用按总字节长度收费，0.02GXS/`KB`。一次转帐手续费计算：`0.01 + 0.02*(KBs of memo) GXS ， 取KB时截断取整`。 带备注的转帐，手续费一般在\[0.01, 0.02\] GXS之间\(假设备注长度不会超过32字节\)。
3. 交易所查询交易历史，处理用户充值时，需要处理用户充值时填入memo的特殊情况。比如交易所提供给用户的memo是1234567，而用户充值填写的memo是"我的memo是1234567!"，类似情况需要考虑。
4. 不建议交易所提供类似GXS123456的memo，把memo作为帐户进行充值。**memo长度和内容无限制，建议memo长度超过10位，并且以数字开头**。
5. 钱包的json rpc接口，帐户名需要传入小写，不能有大写字母。用户提现到公信宝钱包时，需要将绑定的帐户名转为小写。
6. **人工处理用户充值问题**：未正确入帐的交易信息，交易所需要妥善保存下来，以备客服人工入帐。用户提交工单时，需要用户提供txID\(用户可以通过钱包查看当前转帐信息获得\)，txID可以保证用户充值转帐的唯一性。务必注意：**平台保存好人工处理过的txID, 同一txID只处理1次**。如果不同的注册用户使用同一txID提交工单的，属于欺骗！
7. 系统中存在多种资产，其中资产ID（asset\_id）1.3.1为GXS，ID 1.3.0为GXC 。监听不同的用户资产充值时，请务必校验转帐交易中的asset\_id字段。

1. 用户提现。调用transfer3处理用户提现时，转帐数量请传入字段串，加双引号。如下：
   ```
   curl --data '{"jsonrpc": "2.0", "method": "transfer3", "params": ["from_account", "to_account", "100.01", "GXS", "", "GXS",  true], "id": 1}' http://127.0.0.1:8091/rpc
   ```
2. 资产精度，通常为小数点后5位\(`get_asset`接口中的precision字段为资产精度\)，即最小单位为0.00001。公信链中没有小数，数字在系统中被放大了10万倍，所以`get_irreversible_account_history`接口返回的数字，比如转帐的数量，需要除以10万，才是真正的数量。
3. 钱包状态为locked状态时只能查询，不能转帐，不能解密转帐备注。如果需要转帐或者查询交易历史，需要先unlock。
4. **transfer3转帐时，第3个参数转帐数量如果包含小数，必须加双引号，否则转帐会失败。建议转帐数量统一加上双引号。**

##### 相关文档：

1. [witness\_node启动脚本](http://gxb-package.oss-cn-hangzhou.aliyuncs.com/gxb-core/script/witness_start.sh)
2. [cli\_wallet启动脚本](http://gxb-package.oss-cn-hangzhou.aliyuncs.com/gxb-core/script/wallet_start.sh)
3. [备用cli\_wallet启动脚本](http://gxb-package.oss-cn-hangzhou.aliyuncs.com/gxb-core/script/start_backup_wallet.exp)，脚本提供3个主网接入点，如果本地witness\_node暂时不可用，可以执行此脚本，连接主网接入点
4. [公信宝冷钱包离线签名教程](https://doc.gxb.io/core/gxbleng-qian-bao-li-xian-qian-ming.html)
5. [wallet api说明文档](https://doc.gxb.io/core/ming-ling-xing-qian-bao-cli-wallet-api-shuo-ming.html)



