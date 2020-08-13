### 配置私链创始块
LemoChain可以通过创始块配置文件`genesis.json`实现定制。
```json
{
  "founder": "Lemo83GN72GYH2NZ8BA729Z9TCT7KQ5FC3CR6DJG",
  "extraData": "",
  "parentHash": "0x0000000000000000000000000000000000000000000000000000000000000000",
  "gasLimit": 105000000,
  "timestamp": 1539051657,
  "deputyNodesInfo":[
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
- `founder`  16亿预挖LEMO的持有账户
- `extraData` 创始块header中的备注字段，用来对链进行一些说明
- `gasLimit` 创始块交易费用上限，用来限制块大小
- `parentHash` 创始块的父块hash
- `timestamp` 创始块建立时间，精确到秒
- `deputyNodesInfo` 初始的候选节点注册信息
	- `minerAddress` 节点挖矿签名的账号地址
	- `incomeAddress` 收益地址
	- `nodeID` 节点NodeID
	- `host` 节点的p2p host
	- `port` 节点的p2p port
	- `introduction` 节点的自定义介绍

填好上面这个JSON文件中的配置，我们需要在启动每个Lemo节点前对其进行初始化
```
glemo init ./genesis.json --datadir=./data
```

### 配置文件
这是运行LemoChain必备的文件，位于datadir目录下，名为：`config.json`
其中定义了链和本节点的一些运行参数
```json
{
	"chainID": "1203",
	"sleepTime": "3000",
	"timeout": "30000",
	"deputyCount": "17",
	"termDuration": "1000000",
	"interimDuration":"1000",
	"connectionLimit":"100"
}
```
- `chainID` LemoChain的ID
- `sleepTime` 如果一直没有收到交易，那么会等待指定的时间后再出块，以免产生过多没有交易的区块
- `timeout` 各节点出块的超时时间
- `deputyCount`最大共识节点数
- `termDuration` 两个快照块之间间隔的区块数
- `interimDuration` 过渡期区块数
- `connectionLimit` 此节点的最大普通节点连接数

chainID | 说明
---|---
1   | LemoChain主网
100 | LemoChain测试网


### 启动共识节点
共识节点负责记账和生产区块
1. 启动节点控制台
```
glemo console -datadir=./data
```
2. 创建矿工收益账号`incomeAddress`，用于储存挖矿收益和换届奖励余额，可以通过发送修改候选者信息交易来修改此账户
```
// 备份私钥`private`到安全的地方
// 把地址`address`填到`genesis.json`的`founder`字段，以获得预挖LEMO
lemo.account.newKeyPair()
```
3. 创建矿工签名账号`minerAddress`，此账户用于申请候选者，对区块进行签名
```
// 把私钥`private`保存为数据目录下的`nodekey`文件
lemo.account.newKeyPair()
```
4. 配置共识节点。在`genesis.json`的`deputyNodesInfo`中配置一个共识节点信息
其中`nodeID`可以直接填`minerAddress`，用于连接peer握手过程中非对称加密(必须和配置在本地的nodekey对应)

5. 删除数据目录下的`chaindata`目录，重新启动节点
```
glemo console -datadir=./data
```
开始挖矿
```
lemo.mine.start()
```
6. 可以查看或发送账户中的LEMO了。具体命令请查看JS SDK[文档](https://github.com/LemoFoundationLtd/lemo-client)
