## Aquachain

### What is Aquachain?

Aquachain is a distributed computing platform based on proof of work chain technology. Its not a company, and there was no ICO, no pre-mine, no dev fund, no pre-sale, etc. Transactions, once mined, are irreversible and uncensorable.  It is not meant to be a token platform. Contracts deployed on the Aquachain are not guaranteed for longer than 10,000 blocks.

Aquachain is the blockchain, [_AQUA_](Acquiring) is the fuel. You need _AQUA_ to create and interact with contracts, store data, and to send transactions (as a tx fee).

Symbol: Ⱥ or AQUA

Difficulty: 240 seconds (4 minutes)

Hashing Algorithm: ethash (for now...)

Difficulty Readjust: Every block

Coin reward: 1

Max Supply: ~42mil

Chain ID: 61717561

## User Manual

This wiki is able to be edited by anyone.

You are invited to collaborate to improve this documentation.

### **First Boot**

Don't just double click the `exe`, drag and drop into a command prompt, add arguments:

```
aquachain.exe account new
aquachain.exe console
```

Inside the console, you see the **AQUA>** prompt.

You can list accounts with `aqua.accounts`

### **Wallet**

To store your aqua, you need an account. 

One can be generated in three ways:

* `aquachain.exe account new`
* [aquapaper.exe](https://github.com/aquanetwork/aquachain/releases/tag/paper-0.0) paper wallet generator (now built-in! use `aquachain.exe paper`)
* inside the experimental [webwallet](https://github.com/aquanetwork/aquachain/releases/tag/paper-0.0) browser app (now built-in! use `aquachain.exe wallet`) and connect to your local instance

**Sending coins from the console:**

### Most important commands

Check balance with `aqua.balance(aqua.coinbase)`

Check all accounts balances: `balance()`

Send a transaction (easy way): `send`

### Sending a transaction the hard way

Before sending coins, you must unlock the account:

`personal.unlockAccount(aqua.accounts[0])`

This command will send 2 AQUA from "account 0" (first account created) to the typed account below:
```
aqua.sendTransaction({from: aqua.accounts[0], to: '0x3317e8405e75551ec7eeeb3508650e7b349665ff', value:web3.toWei(2,"aqua")});
```

Since its a javascript console, you can do something like this:

```
var destination = '0x3317e8405e75551ec7eeeb3508650e7b349665ff';
aqua.sendTransaction({from: aqua.accounts[0], to: destination, value:web3.toWei(2,"aqua")});
```

Default gas price is 0.1 gwei, if you want to specify a higher gas price you can add it to the tx:

```
var tx = {from: aqua.accounts[0], to: destination, gasPrice: web3.toWei(20, "gwei"), value:web3.toWei(2,"aqua")};
aqua.sendTransaction(tx);
```

### Useful Console Commands 

(Save time! Press tab twice to auto-complete everything.)

```
balance()
aqua.balance(aqua.coinbase)
send
admin.nodeInfo.enode
net.listening
net.peerCount
admin.peers
aqua.coinbase
aqua.getBalance(aqua.coinbase)
personal
aqua.accounts
miner.setAquabase(web3.aqua.accounts[0])
miner.setAquabase(“0x0000000000000000000000000000000000000000”)
miner.start()
miner.stop()
miner.hashrate
aqua.getBlock(0)
aqua.getBlock(“latest”)
aqua.blockNumber 
web3.aqua.getBlock(BLOCK_NUMBER).hash
aqua.syncing
debug.verbosity(6) // highest logging level, 3 is default
```

### **Mining**

See [Mining](Mining)

### **Halp**

[Telegram](https://t.me/AquaCrypto)

[Discord](https://discordapp.com/invite/J7jBhZf)