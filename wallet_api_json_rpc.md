## API Usage
### How to Run and Use the Cli-Wallet
The wallet (cli_wallet) requires a running full node to connect to.
Here is an example using wscat package from npm for websockets:

    $ npm install -g wscat
    $ wscat -c ws://127.0.0.1:8091

get_account:
```
> {"method": "get_account", "params": ["1.2.0"], "id": 2}
< {"id":2,"result":{"id":"1.2.0","membership_expiration_date":"1969-12-31T23:59:59","merchant_expiration_date":"1970-01-01T00:00:00","datasource_expiration_date":"1970-01-01T00:00:00","data_transaction_member_expiration_date":"1970-01-01T00:00:00","registrar":"1.2.0","referrer":"1.2.0","lifetime_referrer":"1.2.0","merchant_auth_referrer":"1.2.0","datasource_auth_referrer":"1.2.0","network_fee_percentage":2000,"lifetime_referrer_fee_percentage":8000,"referrer_rewards_percentage":0,"name":"committee-account","owner":{"weight_threshold":1,"account_auths":[],"key_auths":[],"address_auths":[]},"active":{"weight_threshold":22743,"account_auths":[["1.2.6",45474],["1.2.7",1],["1.2.8",1],["1.2.9",1],["1.2.10",1],["1.2.11",1],["1.2.12",1],["1.2.13",1],["1.2.14",1],["1.2.15",1],["1.2.16",1]],"key_auths":[],"address_auths":[]},"options":{"memo_key":"GXC1111111111111111111111111111111114T1Anm","voting_account":"1.2.5","num_witness":0,"num_committee":0,"votes":[],"extensions":[]},"statistics":"2.6.0","whitelisting_accounts":[],"blacklisting_accounts":[],"whitelisted_accounts":[],"blacklisted_accounts":[],"owner_special_authority":[0,{}],"active_special_authority":[0,{}],"top_n_control_flags":0}}
```
get_block:
```
> {"method": "get_block", "params": ["1734131"], "id": 3}
< {"id":2,"result":{"previous":"001a75f2eb95b9680ec60999dddd3ca576f75ea0","timestamp":"2017-08-14T09:34:54","witness":"1.6.15","transaction_merkle_root":"a79e5c6ab55ede9f642dffbf8fd84ac60a0663aa","extensions":[],"witness_signature":"207779af833bfcaf30b0cd05f58cd7fb48da8610a3696b10c03e2fae4b47c2d02675e43db499d4fd49644101fa3cbbbcf1db3f20bd4e8109d54f8ee4e9d52a9f06","transactions":[{"ref_block_num":30194,"ref_block_prefix":1756993003,"expiration":"2017-08-14T09:35:09","operations":[[0,{"fee":{"amount":9493,"asset_id":"1.3.1"},"from":"1.2.3569","to":"1.2.2999","amount":{"amount":10000,"asset_id":"1.3.1"},"memo":{"from":"GXC7Mg7KTPVq95FEwQyfUBzsPJuLLwQ4hnQZ8njUvhzk5gDauvPBT","to":"GXC5yRwAseZhPBorMmxXhQvmvsDzoJJbQnau5fFboGr5V2zGZPWsk","nonce":"384692041497080","message":"1d9adbca0094f188b4ac6c79bb8d0a20"},"extensions":[]}]],"extensions":[],"signatures":["1f48a49aed8a1fa3585765217a16ece94aafc7c338b0d213a0c63a775d0b87c5705c376e72f643a35fb0b29b096c68ac75c21f10f06aba93d209f5e049dd4dbd35"],"operation_results":[[0,{}]]}],"block_id":"001a75f3601424572f2c8eefc779f352705845e1","signing_key":"GXC5518RfYofDn3bWEHhNss7PSez965VtUaiQWRmJMrMq8KE9miuL","transaction_ids":["5ee8bbeace5e0860e080a61919132e0273b3a0a1"]}}
```

### Use JSON-RPC

We can do the same thing using an HTTP client such as curl for API's.

```
curl --data '{"jsonrpc": "2.0", "method": "get_account", "params": ["1.2.0"], "id": 2}' http://127.0.0.1:8091/rpc
curl --data '{"jsonrpc": "2.0", "method": "get_block", "params": ["1734131"], "id": 3}' http://127.0.0.1:8091/rpc

```
### Wallet API Calls
#### General Calls

##### 1. set\_password

####### Sets a new password on the wallet. The wallet must be either ‘new’ or ‘unlocked’ to execute this command.
####### usage: set\_password new\_password

####### parameters ：

| parameters |  explanations |
| :--- | :--- |
| new\_password | a new password on the wallet |

####### example：

```
unlocked >>> set_password my_password
null

locked >>>
```

##### 2. unlock

####### 说明：解锁钱包，如果钱包已经是unlocked状态，执行unlock后仍然是unlocked状态

####### usage: unlock my\_password

####### 参数：

| parameters |  explanations |
| :--- | :--- |
| my\_password | 钱包密码 |

####### 示例：

```
locked >>> unlock my_password
null

unlocked >>>
```

##### 3. import\_key

####### 说明：将帐户的私钥导入到钱包

####### usage: import\_key account\_name\_or\_id wif\_private\_key true

####### 参数：

| parameters |  explanations |
| :--- | :--- |
| account\_name\_or\_id | 帐户名或者帐户id |
| wif\_private\_key | 帐户私钥 |
| true | true表示执行 |

##### 4. dump\_private\_keys

####### 说明：打印钱包拥有的所有公私钥对

####### usage: dump\_private\_keys

####### 参数: 无

####### 

##### 5. get\_account

####### 说明：查询指定帐户信息，参数可以为帐户名或者帐户id

####### usage: get\_account account\_name\_or\_id

####### 参数: account\_name\_or\_id

| parameters |  explanations |
| :--- | :--- |
| account\_name\_or\_id | 帐户名或id |

####### 

##### 6.  list\_account\_balances

####### 说明：查询帐户余额

####### usage: list\_accounts\_balances account\_name\_or\_id

####### 参数: account\_name\_or\_id

| parameters |  explanations |
| :--- | :--- |
| account\_name\_or\_id | 帐户名或者帐户id |

##### 7.  get\_account\_history

####### 说明：查询帐户最近的交易记录

####### usage: get\_account\_history account\_name\_or\_id limit\_num

####### 参数：account\_name\_or\_id, limit\_num

| parameters |  explanations |
| :--- | :--- |
| account\_name\_or\_id | 帐户名或者帐户id |
| limit\_num | 最多显示最近limit\_num条交易记录 |

##### 8.  get_account_history_by_operations

####### 说明：查询帐户最近的交易记录，返回结果包含txID

####### usage: get_account_history_by_operations account_name_or_id [0,1,2] limit\_num

####### 参数：account_name_or_id [operations] limit\_num

| parameters |  explanations |
| :--- | :--- |
| account\_name\_or\_id | 帐户名或者帐户id |
| [operations] | 只返回operations指定的交易操作，比如[0]表示转帐，多个operation用逗号隔开 |
| limit\_num | 最多显示最近limit\_num条交易记录 |

##### 9. transfer

####### 说明：转帐操作

####### usage: transfer gxb1 gxb2 100 GXS "transfer memo" true

####### 参数：from\_account to\_account amount GXS "memo" BROADCAST

| parameters |  explanations |
| :--- | :--- |
| from\_account | 转帐发起帐户 |
| to\_account | 转帐接收帐户 |
| amount | 转帐数目 |
| GXS | 转帐资产,GXS表示公信股 |
| memo | 转帐备注，交易所用户充值时需要填写备注 |
| true | true表示真正执行 |

##### 10.  transfer2

####### 说明：转帐操作，参数同transfer, 返回结果中包含当前交易的id

####### usage: transfer2 gxb1 gxb2 100 GXS "transfer memo" true

####### 参数：from\_account to\_account amount GXS "memo" BROADCAST

| parameters |  explanations |
| :--- | :--- |
| from\_account | 转帐发起帐户 |
| to\_account | 转帐接收帐户 |
| amount | 转帐数目 |
| GXS | 转帐资产,GXS表示公信股 |
| memo | 转帐备注，交易所用户充值时需要填写备注 |
| true | true表示真正执行 |

##### 11. get\_block

####### 说明：获取指定区块信息

####### usage: get\_block block\_num

####### 参数：block\_num

| parameters |  explanations |
| :--- | :--- |
| block\_num | 区块号 |

##### 12. info

####### 说明：获取区块链信息，可以用此命令查询最新区块高度

####### usage: info

####### 参数：无

####### 

##### 13. help

####### 说明：帮助命令，此命令会返回钱包支持的所有接口

####### usage: help

####### 参数：无

####### 

##### 14. gethelp

####### 说明：帮助命令，查看指定钱包命令的调用方法

####### usage: gethelp command

####### 参数：command

| parameters |  explanations |
| :--- | :--- |
| command | 查询的命令行接口 |