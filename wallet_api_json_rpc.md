## API Usage
### use wscat call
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

### Use http call

We can do the same thing using an HTTP client such as curl for API's.

```
curl --data '{"jsonrpc": "2.0", "method": "get_account", "params": ["1.2.0"], "id": 2}' http://127.0.0.1:8091/rpc
curl --data '{"jsonrpc": "2.0", "method": "get_block", "params": ["1734131"], "id": 3}' http://127.0.0.1:8091/rpc

```
### Wallet API Calls

##### 1. set_password

Sets a new password on the wallet. The wallet must be either ‘new’ or ‘unlocked’ to execute this command.
###### usage: set\_password my\_new_password

###### parameters ：

| parameters | explanations |
| :--- | :--- |
| new_password | a new password on the wallet |

###### example：

```
unlocked >>> set_password my_new_password
null
```

###### 2. unlock

Unlocks the wallet.
The wallet remain unlocked until the lock is called or the program exits.

###### usage: unlock my\_password

###### parameters
| parameters | explanations |
| :--- | :--- |
| my_password | the password previously set with set_password |

###### example：

```
locked >>> unlock my_password
null

unlocked >>>
```

###### 3. import\_key

Imports the private key for an existing account.
The private key must match either an owner key or an active key for the named account.

###### usage: import\_key account\_name\_or\_id wif\_private\_key true

###### parameters：

| parameters | explanations |
| :--- | :--- |
| account\_name\_or\_id | the account owning the key |
| wif\_private\_key | the private key in WIF format |
| true |  default true |

###### 4. dump_private_keys

Dumps all private keys owned by the wallet.
The keys are printed in WIF format. You can import these keys into another wallet using import_key()

###### usage: dump\_private\_keys

###### 5. get\_account

Returns information about the given account.

###### usage: get\_account account\_name\_or\_id

###### parameters: account\_name\_or\_id

| parameters | explanations |
| :--- | :--- |
| account\_name\_or\_id | the name or id of the account to provide information about |


###### 6.  list\_account\_balances

List the balances of an account. Each account can have multiple balances, one for each type of asset owned by that account. The returned list will only contain assets for which the account has a nonzero balance

###### usage: list\_accounts\_balances account\_name\_or\_id

###### parameters: account\_name\_or\_id

| parameters | explanations |
| :--- | :--- |
| account\_name\_or\_id | the name or id of the account whose balances you want |

###### 7.  get\_account\_history

Returns the most recent operations on the named account.
This returns a list of operation history objects, which describe activity on the account.

###### usage: get\_account\_history account\_name\_or\_id limit\_num

###### parameters：account\_name\_or\_id, limit\_num

| parameters | explanations |
| :--- | :--- |
| account\_name\_or\_id | the name or id of the account |
| limit\_num | the number of entries to return (starting from the most recent) |

###### 8.  get_account_history_by_operations

Returns the most recent operations on the named account. txID will be included in returned transactions.

###### usage: get_account_history_by_operations account_name_or_id [0,1,2] limit\_num

###### parameters：account_name_or_id [operation ids] start limit\_num

| parameters | explanations |
| :--- | :--- |
| account\_name\_or\_id | the name or id of the account |
| [operations] | operation ids, for example, [0] stands for transfer operation |
| start | start sequnence num, 1 stands for the earliest operation  |
| limit\_num | the number of entries to return（starting from start） |

###### 9. transfer

Transfer an amount from one account to another.

###### usage: transfer gxb1 gxb2 100 GXS "transfer memo" true

###### parameters：from\_account to\_account amount GXS "memo" BROADCAST

| parameters | explanations |
| :--- | :--- |
| from\_account | the name or id of the account sending the funds |
| to\_account | the name or id of the account receiving the funds |
| amount | the amount to send  |
| GXS | the symbol or id of the asset to send, GXS stands for GxShares |
| memo | a memo to attach to the transaction |
| true | true to broadcast the transaction on the network |

###### 10.  transfer2

This method works just like transfer, except it always broadcasts and returns the transaction ID along with the
signed transaction.

###### usage: transfer2 gxb1 gxb2 100 GXS "transfer memo" true

###### parameters：from\_account to\_account amount GXS "memo" BROADCAST

| parameters | explanations |
| :--- | :--- |
| from\_account | the name or id of the account sending the funds |
| to\_account | the name or id of the account receiving the funds |
| amount | the amount to send  |
| GXS | the symbol or id of the asset to send, GXS stands for GxShares |
| memo | a memo to attach to the transaction |
| true | true to broadcast the transaction on the network |

###### 11. get\_block

Retrieve a full, signed block.

###### usage: get\_block block\_num

###### parameters：block\_num

| parameters | explanations |
| :--- | :--- |
| block\_num | Height of the block to be returned |

###### 12. info

Returns info such as client version, git version of graphene/fc, version of boost, openssl.

###### usage: info


###### 13. help

Returns a list of all commands supported by the wallet API.

###### usage: help

###### 14. gethelp

Returns detailed help on a single API command.

###### usage: gethelp command

###### parameters：command

| parameters | explanations |
| :--- | :--- |
| command | the name of the API command you want help with |
