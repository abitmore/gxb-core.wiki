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

* help()
    Returns a list of all commands supported by the wallet API.