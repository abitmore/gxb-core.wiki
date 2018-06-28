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
# 可以使用2个参数，节省内存： --track-account 和 --partial-operations=true
nohup ./programs/witness_node/witness_node --data-dir=trusted_node --rpc-endpoint="127.0.0.1:28090" \
--p2p-endpoint="0.0.0.0:6789" --log-file --track-account "\"1.2.2999\""  --track-account "\"1.2.3000\"" \
--partial-operations=true --data-transaction-lifetime=1  >>witness.out 2>&1 &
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

# 每个账户在内存中最多保存NUM条交易记录，默认是全部
--max-ops-per-account=NUM 

# 和--track-account / --max-ops-per-account 选项结合，可以进一步节省内存，建议带上此参数
--partial-operations=true 

# 数据交易相关的数据，内存中只保存最近1小时
--data-transaction-lifetime=1

```

**目前全节点程序占用内存20GB+，运行时务必带上--track-account account\_id\(此处为1.2.x格式的帐户id\)、--partial-operations=true和--data-transaction-lifetime=1 参数，内存中只保存交易所帐户的交易历史，内存可以控制在4GB。**

```
# 请将1.2.2999 替换成交易所的账户数字 ID ,"1.2."表示类型是账户
--track-account="\"1.2.2999\""
--partial-operations=true
```

完全同步区块需要6小时左右。
通过后台日志文件```tail -f trusted\_node/logs/witness.log```可查看区块同步进度。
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


区块同步完成后，可以运行命令行钱包cli\_wallet。

### 4. 运行命令行钱包cli\_wallet

命令行钱包cli\_wallet连接witness\_node:

```bash
./programs/cli_wallet/cli_wallet -s ws://127.0.0.1:28090 \
--enable-rpc-log -r 127.0.0.1:8091 --data-dir=trusted_node
```

cli\_wallet启动参数：

```
# 连接witness_node节点的websocket rpc地址
-s

# cli_wallet提供的rpc服务地址
# 注意：不要配置为0.0.0.0，因为所有主机都可以访问你的钱包。
-r 127.0.0.1:8091

# 运行在守护进程模式
-d 

& 表示程序后台运行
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
 # participation表示见证人参与率，见证人参与率必须大于70，网络才是正常的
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
**[注意] 新创建的帐户，需要等区块同步完成后，才可以导入帐户私钥。**


```
// 列出钱包已导入的帐户
unlocked >>> list_my_accounts
```

```
// 查看帐户信息
unlocked >>> get_account account_name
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
// 查询最新区块高度， 其中返回结果中head_block_number即最新区块高度
unlocked >>> get_object 2.1.0
```

```
// 查询区块信息，查询时指定区块号
unlocked >>> get_block 881577
```

```
// 根据资产名字，查询资产信息
locked >>> get_asset GXS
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

#### 2. 通过账户查询账户的交易历史，以及获取交易的txID

cli\_wallet不仅提供了命令行接口，还提供了json rpc接口。 钱包开启了 http rpc 方式的 API 服务时，效果与在钱包里输入命令相同。可以过wscat或者使用http客户端\(如curl\)来调用。

其中method 传入命令名，params 数组传入参数清单\(无参数时，params传空数组\)， id为请求的标识，返回结果中的id和请求id一致。如果执行成功，结果会有 result ，否则会有 error

cli\_wallet提供了4个查询交易历史的接口：`get_account_history`、 `get_relative_account_history`、`get_account_history_by_operations`和`get_irreversible_account_history`。推荐使用`get_irreversible_account_history`接口，它只返回不可逆交易历史，并且包含每一笔交易的txID。4个接口在[wallet api说明文档](https://doc.gxb.io/core/ming-ling-xing-qian-bao-cli-wallet-api-shuo-ming.html)里都有说明。以`get_irreversible_account_history`为例，步骤如下：  
1. 解锁钱包。  
2. 根据帐户id查询交易历史。

**详细过程如下，以帐户gxb-light为例**：

#### 1. 解锁钱包:

###### request：

```js
// unlock解锁钱包，其中my_password为解锁密码
curl --data '{"jsonrpc": "2.0", "method": "unlock", "params": ["my_password"], "id": 1}' http://127.0.0.1:8091/rpc
```

解锁成功，返回：

```js
{"id":1,"jsonrpc":"2.0","result":null}
```

#### 2. 调用钱包的`get_irreversible_account_historys`接口， 查询帐户的不可逆交易历史，接口返回信息包含txID:

若没有调用unlock解锁钱包，则查询出的转帐交易memo是无法解密的。此处，只有交易双方才能解密memo。

###### request:

```js
// 调用参数：get_irreversible_account_history <account_name> <[operation types]> <start> <limit>
// <account_name> 为帐户名或者帐户id，帐户名需要为小写
// <[operation types]> 为筛选用的operation type数组，只查询指定类型的交易历史，若传入空[]，则表示获取全部类型的交易历史；如果只查询转帐交易历史，可以传入[0] 
// <start> 为起始序号，最早一笔交易历史序号为1 
// <limit> 为limit，表示获取limit笔交易历史
// get_irreversible_account_history接口返回结果中，包含详细交易历史，和下一次翻页查询时的起始序号(start参数)
curl --data '{"jsonrpc": "2.0", "method": "get_irreversible_account_history", "params": ["gxb-light",[0], 1, 10], "id": 1}' http://127.0.0.1:8091/rpc
```

###### response:

```js
{
  "id": 1,
  "jsonrpc": "2.0",
  "result": {
    "next_start_sequence":28，// 下一次调用get_irreversible_account_history时，需要传入的起始序号(start参数)
    "result_count":10，// 筛选后实际返回的记录数量，若小于limit，则表示已经查询到最新的交
    "details": [{ //  返回的details是一个数组，每个item是一笔交易
      "memo": "abcdef196702323",  // 此为解密过的memo，只有交易双方才能解密memo
      "description": "Transfer 3099 GXS from gxb-light to yunbi-gxs -- Memo: 196702323   (Fee: 0.09493 GXS)", //交易描述
      "op": {  // 交易中包含的操作
        "id": "1.11.3436",
        "op": [0, {// 序号0表示转帐
          "fee": {
            "amount": 9493,// 操作的手续费为(9493/100000) GXS，数字要除以100000
            "asset_id": "1.3.1" //  资产1.3.1是GXS
          },
          "from": "1.2.3054",// 转帐的发起帐户
          "to": "1.2.2999",// 转帐的接收帐户
          "amount": {
            "amount": 300000,  // 转帐金额为(300000/100000) 即3个GXS ，数字要除以100000
            "asset_id": "1.3.1"
          },
          "memo": {
            "from": "GXC68o9LkFKv5ihSt6z9oTmc7wVALUmT5Kd75BTy9rMp38wSuWU5N",
            "to": "GXC5yRwAseZhPBorMmxXhQvmvsDzoJJbQnau5fFboGr5V2zGZPWsk",
            "nonce": "384187316390066",
            "message": "1c05a47a362361c0cf2dba52d08f3517"  // 此为加密的memo
          },
          "extensions": []
        }],
        "result": [0, {}],
        "block_num": 1115034, // 交易被打包进哪个区块，所属的区块号(区块高度)
        "trx_in_block": 0,// 交易在区块中的索引位置
        "op_in_trx": 0,
        "virtual_op": 3482
      },
      "transaction_id": "f9f8f8359c59ac1341516facdf30c98fd5d57b5b"
    }, {
      "memo": "",
      "description": "Transfer 7100 GXS from yunbi-gxs to gxb-light   (Fee: 1 GXC)",
      "op": {
        "id": "1.11.3331",
        "op": [0, {
          "fee": {
            "amount": 100000,
            "asset_id": "1.3.0"
          },
          "from": "1.2.2999",
          "to": "1.2.3054",
          "amount": {
            "amount": 710000000,
            "asset_id": "1.3.1"
          },
          "extensions": []
        }],
        "result": [0, {}],
        "block_num": 1000766,
        "trx_in_block": 0,
        "op_in_trx": 0,
        "virtual_op": 3377
      },
      "transaction_id": "7c64c51ee931043ca1bc6791efc942e94b8236af"
    }]
  }
}
```

**注意：对交易所来说，转帐操作的资产id必须要是1.3.1\(GXS\)。**

#### 不可回退区块

调用cli\_wallet的`get_dynamic_global_properties`接口，查看当前最大的不可回退区块号\(也即最大的不可回退区块高度\)。小于此区块高度的区块，其包含的交易都是已经被确认不可回退的。

cli\_wallet提供的`get_irreversible_account_history`接口，返回的结果是不可回退的，即最终被确认过的交易。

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

1. cli\_wallet连接witness\_node时，返回"Timer Expired"连接失败。 原因是开启了ufw，可以关闭ufw并reboot， 或者自行配置ufw。

2. 建议使用脚本启动程序\(脚本中的帐户id需要做修改\)： [witness\_node启动脚本](http://gxb-package.oss-cn-hangzhou.aliyuncs.com/gxb-core/script/witness_start.sh) 和 [cli\_wallet启动脚本](http://gxb-package.oss-cn-hangzhou.aliyuncs.com/gxb-core/script/wallet_start.sh)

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



