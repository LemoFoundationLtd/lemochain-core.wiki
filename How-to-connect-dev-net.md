1. Download the newest [LemoChain](https://github.com/LemoFoundationLtd/lemochain-go/releases), then decompress it

2. Download and install [MySQL](https://dev.mysql.com/downloads/installer/) v5.3 or any later version. Create a database named `lemochain` by the command below
```mysql
CREATE DATABASE lemochain;
```

3. Set the database user and password:  
Enter the `data` directory, edit the `dbUri` line in file `config.json` like below (no brackets)
```
"dbUri": "[user]:[password]@tcp(127.0.0.1:3306)/lemochain?charset=utf8mb4"
```

4. We need Set deputy node information first to access dev-net:  
   	Enter the `data` directory. Make a file which named `whitelist` without suffix. Fill the file with the lines below:
	```
	5e3600755f9b512a65603b38e30885c98cbac70259c3235c9b3f42ee563b480edea351ba0ff5748a638fe0aeff5d845bf37a3b437831871b48fd32f33cd9a3c0@149.28.68.93:7003
	ddb5fc36c415799e4c0cf7046ddde04aad6de8395d777db4f46ebdf258e55ee1d698fdd6f81a950f00b78bb0ea562e4f7de38cb0adf475c5026bb885ce74afb0@149.28.68.93:7005
	7739f34055d3c0808683dbd77a937f8e28f707d5b1e873bbe61f6f2d0347692f36ef736f342fb5ce4710f7e337f062cc2110d134b63a9575f78cb167bfae2f43@149.28.25.8:7003
	34f0df789b46e9bc09f23d5315b951bc77bbfeda653ae6f5aab564c9b4619322fddb3b1f28d1c434250e9d4dd8f51aa8334573d7281e4d63baba913e9fa6908f@45.77.121.107:7003
	5b980ffb1b463fce4773a22ebf376c07c6207023b016b36ccfaba7be1cd1ab4a91737741cd43b7fcb10879e0fcf314d69fa953daec0f02be0f8f9cedb0cb3797@63.211.111.245:7003
	0e53292ab5a51286d64422344c6b0751dc1429497fe72820a0a273c70e35bbbe8196af0c5526588fee62f1b68558773501d32e5d552fd9863d740f30ed41f4b0@149.28.68.93:7006
	c7021a9c903da38ed499f486dba4539fbe12b8878d43e566674beebd36746e77c827a2849db3c1289e0adf25fce294253be5e7c9bb65d0b94cf8a7ec34c91468@149.28.68.93:7007
	```

5. Double click `start.bat` to run a LemoChain node. It will show the progress of blocks synchronization. Wait a moment to its end

6. Create an account. Input the command below:
	```
	lemo.account.newKeyPair()
	```
	It will pint your account `address`, and the account `private` which is used to transfer LEMO. Please copy and save the `private` to somewhere in your computer.

7. Apply for LEMO on dev-net:  
Subscribe the official account in wechat named `LemoChain` . Send your account address, then you can receive LEMO on dev-net  
![wechat qr code](https://raw.githubusercontent.com/wiki/LemoFoundationLtd/lemochain-go/wechat_LemoChain.jpg)

8. try commands by use SDK:
	- Input `lemo.account.getBalance("YOUR ADDRESS")` to check if the LEMO is in your account
	- Input `lemo.tx.sendTx("YOUR PRIVATE", {to:"ANOTHER ACCOUNT ADDRESS", amount:"10000000000000000"})` to transfer LEMO to others
	- More commands are in this [doc](https://github.com/LemoFoundationLtd/lemo-client/blob/master/README.md)
