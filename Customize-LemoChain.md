### Defining the private genesis state
First, you'll need to create the genesis state of your networks, which all nodes need to be aware of and agree upon. This consists of a JSON file is called `genesis.json`:
```json
{
	"founder": "Lemo83GN72GYH2NZ8BA729Z9TCT7KQ5FC3CR6DJG",
	"extraData": "",
	"gasLimit": 105000000,
	"timestamp": 1539051657,
	"deputyNodesInfo": [
		{
			"minerAddress":  "Lemo83JW7TBPA7P2P6AR9ZC2WCQJYRNHZ4NJD4CY",
			"incomeAddress": "Lemo83GN72GYH2NZ8BA729Z9TCT7KQ5FC3CR6DJG",
			"nodeID":        "0x5e3600755f9b512a65603b38e30885c98cbac70259c3235c9b3f42ee563b480edea351ba0ff5748a638fe0aeff5d845bf37a3b437831871b48fd32f33cd9a3c0",
			"host":          "10.0.22.23",
			"port":          "7001",
			"introduction":  "the first node",
		},
		{
			"minerAddress":  "Lemo83JW7TBPA7P2P6AR9ZC2WCQJYRNHZ4NJD4CY",
			"incomeAddress": "Lemo83JW7TBPA7P2P6AR9ZC2WCQJYRNHZ4NJD4CY",
			"nodeID":        "0xddb5fc36c415799e4c0cf7046ddde04aad6de8395d777db4f46ebdf258e55ee1d698fdd6f81a950f00b78bb0ea562e4f7de38cb0adf475c5026bb885ce74afb0",
			"host":          "10.0.22.23",
			"port":          "7002",
			"introduction":  "I am the second node",
		}
	]
}
```
- `founder`  The owner of the 1.6 billion pre-miner LEMO.
- `extraData` A property in genesis block's header, it is used to store some description about the chain.
- `gasLimit` The transactions' gas limit of genesis block, it is used to limit the number of transactions in one block.
- `timestamp` The genesis creation timestamp seconds.
- `deputyNodesInfo` Initial deputy node list
	- `minerAddress` The address of the private key to sign block
	- `incomeAddress` The account address to receive mining benefit
	- `nodeID` The LemoChain node ID, it is from the public key whose private key is using for sign blocks
	- `host` The node's p2p host. Just for disply
	- `port` The node's p2p port. Just for disply
	- `introduction` introduction of the node. Just for disply

With the genesis state defined in the above JSON file, you'll need to initialize every glemo node with it prior to starting it up to ensure all blockchain parameters are correctly set:
```
glemo init ./genesis.json -datadir=./data
```

### configuration file
It is necessary for running LemoChain. It is located in `datadir` and named as `config.json`  
It defines initial deputy node list and some running configuration about this node.
```json
{
	"chainID": "1203",
	"sleepTime": "1000",
	"timeout": "30000",
	"deputyCount": "17",
	"termDuration": "1000000",
	"interimDuration":"1000",
	"connectionLimit":"100"
}
```
- `chainID` The ID of LemoChain
- `sleepTime` Sleep and stop making blocks. After this time, it will make block til receive any transaction
- `timeout` The maximum limit of block generation for every nodes
- `deputyCount` The maximum Deputy node number
- `termDuration` The block numbers between to snapshot blocks
- `interimDuration` The block numbers of interim period
- `connectionLimit` The maximum number of delay node connections

chainID | description
---|---
1 | LemoChain main net
100 | LemoChain develop net

### Running nodes
Deputy nodes confirm transactions and produce blocks.
1. Run glemo with `console` command.
```
glemo console -datadir=./data
```
2. Create miner benefit account `incomeAddress` to receive mining benefit and term reward.
```
// Backup `private` to safe place
// Fill `address` with `founder` of `genesis.json`. So you can get the pre-mined LEMO
lemo.account.newKeyPair()
```
3. Create miner signing account`minerAddress`, this account is used to apply for candidates and sign blocks.
```
// Save `private` as file `nodekey` in datadir
lemo.account.newKeyPair()
```
4. Set deputy node information in `deputyNodesInfo` of `genesis.json`  
The `nodeID` can be filled by `minerAddress`, it is used in p2p handshake.

5. Remove the directory `chaindata` in datadir, restart node
```
glemo console -datadir=./data
```
Start mining
```
lemo.mine.start()
```
6. You can check or transfer LEMO in your account. More command is in JS SDK[Documentation](https://github.com/LemoFoundationLtd/lemo-client)
