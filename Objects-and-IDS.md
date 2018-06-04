#

In contrast to most cryptocurrency wallets, GXB-Core has a different model to represent the blockchain, its transactions and accounts.

## Objects

On the GXB-Core blockchains there are no addresses, but objects identified by a uniqueid, antypeand aspacein the form:

| space.type.id |
| :--- |


## List of commonly used objects

| ID | Object Type |
| :--- | :--- |
| 1.1.x | base object |
| 1.2.x | account object |
| 1.3.x | asset object |
| 1.5.x | committee member object |
| 1.6.x | witness object |
| 1.10.x | proposal object |
| 1.11.x | operation history object |
| 1.13.x | vesting balance object |
| 1.14.x | worker object |
| 1.15.x | balance object |
| 1.25.x | lock_balance object |
| 2.0.x | global\_property\_object |
| 2.1.x | dynamic\_global\_property\_object |
| 2.3.x | asset\_dynamic\_object |
| 2.5.x | account\_balance\_object |
| 2.6.x | account\_statistics\_object |
| 2.7.x | transaction\_object |
| 2.8.x | block\_summary\_object |
| 2.9.x | account\_transaction\_history\_object |
| 2.10.x | blinded\_balance\_object |
| 2.11.x | chain\_property\_object |
| 2.12.x | witness\_schedule\_object |
| 2.13.x | budget\_record\_object |
| 2.14.x | special\_authority\_object |

## Examples

To get a feeling about what these objects do, we recomment to obtain these examplary objects:

* 2.0.0 \(global blockchain parameters\)
* 2.1.0 \(current blockchain data\)
* 1.2.0 \(committee-account details\)
* 1.3.0 \(core asset details\)


