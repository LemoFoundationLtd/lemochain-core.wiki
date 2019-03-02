### Defining the private genesis state
First, you'll need to create the genesis state of your networks, which all nodes need to be aware of and agree upon. This consists of a JSON file is called `genesis.json`:
```json
{
  "founder": "Lemo83GN72GYH2NZ8BA729Z9TCT7KQ5FC3CR6DJG",
  "extraData": "",
  "parentHash": "0x0000000000000000000000000000000000000000000000000000000000000000",
  "gasLimit": 105000000,
  "timestamp": 1539051657,
  "deputyNodes":[
		{
			"minerAddress": "Lemo83GN72GYH2NZ8BA729Z9TCT7KQ5FC3CR6DJG",
			"nodeID": "0x5e3600755f9b512a65603b38e30885c98cbac70259c3235c9b3f42ee563b480edea351ba0ff5748a638fe0aeff5d845bf37a3b437831871b48fd32f33cd9a3c0",
			"ip": "127.0.0.1",
			"port": 7001,
			"rank": 0,
			"votes": "17"
		},
		{
			"minerAddress": "Lemo83JW7TBPA7P2P6AR9ZC2WCQJYRNHZ4NJD4CY",
			"nodeID": "0xddb5fc36c415799e4c0cf7046ddde04aad6de8395d777db4f46ebdf258e55ee1d698fdd6f81a950f00b78bb0ea562e4f7de38cb0adf475c5026bb885ce74afb0",
			"ip": "127.0.0.1",
			"port": 7002,
			"rank": 1,
			"votes": "16"
		}
	]
}
```
- `founder`  The owner of the 1.6 billion pre-miner LEMO.
- `extraData` A property in genesis block's header, it is used to store some description about the chain.
- `gasLimit` The transactions' gas limit of genesis block, it is used to limit the number of transactions in one block.
- `parentHash` The parent block's hash of genesis block.
- `timestamp` The genesis creation timestamp seconds.
- `deputyNodes` Initial deputy node list
	- `minerAddress` The account address to receive mining benefit
	- `nodeID` The LemoChain node ID, it is from the public key whose private key is using for sign blocks
	- `ip` Deputy node IP address
	- `port` The port to connect other nodes
	- `rank` The rank of all deputy nodes
	- `votes` The votes count

With the genesis state defined in the above JSON file, you'll need to initialize every glemo node with it prior to starting it up to ensure all blockchain parameters are correctly set:
```
glemo init path/to/genesis.json -datadir=path/to/custom/data/folder
```

### configuration file
It is necessary for running LemoChain. It is located in `datadir` and named as `config.json`
It defines initial deputy node list and some running configuration about this node.
```json
{
	"chainID": "1203",
	"sleepTime": "3000",
	"timeout": "10000",
	"dbUri": "root:123456@tcp(127.0.0.1:3306)/lemochain?charset=utf8mb4",
	"dbDriver": "mysql",
    "termDuration": "1000000",
    "interimDuration":"1000"
}
```
- `chainID` The ID of LemoChain
- `sleepTime` Wait seconds to generation block for fear that there is no transactins in block
- `timeout` The maximum limit of block generation for every nodes
- `dbUri` The connection string of database. It is like `[USER_NAME]:[PASSWORD]@tcp([IP]:[PORT])/[DB_NAME]?charset=utf8mb4`
- `dbDriver` The type of database driver
- `termDuration` The block numbers between to snapshot blocks
- `interimDuration` The block numbers of interim period

chainID | description
---|---
1 | LemoChain main net
100 | LemoChain develop net

### Running nodes
Deputy nodes confirm transactions and produce blocks.
1. Run glemo with `console` command.
```
glemo console -datadir=path/to/custom/data/folder
```
2. Create miner benefit account to receive mining benefit
```
// Backup `private` to safe place
// Fill `address` with `founder` of `genesis.json`. So you can get the pre-mined LEMO
lemo.account.newKeyPair()
```
3. Create miner signing account. (You can use the account in step 2, but it's not safe)
```
// Save `private` as file `nodekey` in datadir
lemo.account.newKeyPair()
```
4. Set deputy node information in `deputyNodes` of `genesis.json`, like this:
```
{
	"minerAddress": "", // The address of miner benefit account
	"nodeID": "", // The public of miner signing account
	"ip": "127.0.0.1", // Deputy node IP address
	"port": 7001, // The port to connect other nodes
	"rank": 0, // The initial rank of all deputy nodes
	"votes": "17" // The initial votes count
}
```
The `minerAddress` is address of miner benefit account. The `nodeID` is `public` key of miner signing account

5. Remove the directory `chaindata` in datadir, restart node
```
glemo console -datadir=path/to/custom/data/folder
```
Start mining
```
lemo.mine.start()
```
6. You can check or transfer LEMO in your account. More command is in JS SDK[Documentation](https://github.com/LemoFoundationLtd/lemo-client)
