1. Download the newest [LemoChain](https://github.com/LemoFoundationLtd/lemochain-go/releases), then decompress it

2. We need init the genesis block first to access main-net:  
   	Execute `init.bat` or `init.sh`. Wait a moment to its end

3. Execute `init.bat` or `init.sh` to run a LemoChain node. It will show the progress of blocks synchronization. Wait to its end. This may take a long time

4. Create an account. Input the command below:
	```
	lemo.account.newKeyPair()
	```
	It will pint your account `address`, and the account `private` which is used to transfer LEMO. Please copy and save the `private` to somewhere in your computer.

5. Transfer some LEMO into the account. You can use the [Transfer Across Chain](https://develop.lemofund.com/tac) System.

6. try commands by use SDK:
	- Input `lemo.account.getBalance("YOUR ADDRESS")` to check if the LEMO is in your account
	- Input `lemo.tx.sendTx({from:"YOUR ADDRESS", to:"ANOTHER ACCOUNT ADDRESS", amount:"1000000000000000000"}, "YOUR PRIVATE")` to transfer 1 LEMO to others
	- More commands are in this [doc](https://github.com/LemoFoundationLtd/lemo-client/blob/master/README.md)
