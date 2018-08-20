## New Mining Software

do not use aquaminer unless testing. you wont get good hashrates compared to the c++ miner.

now, use aquacppminer.

Grab it here: https://bitbucket.org/cryptogone/aquacppminer/downloads

[Pool Mining](#pool-mining)

[Solo Mining](#solo-mining)

## Pool mining

### Create new wallet

Note: linux and osx (darwin) users can just remove the '.exe' from instructions.

Grab [aquachain.exe](https://github.com/aquanetwork/aquachain/releases/)

Unzip, and optionally rename from aquachain-1.7.0-windows-amd64.exe to aquachain.exe

`aquachain.exe account new` (console wallet)

or 

`aquachain.exe paper` (not password encrypted)

Make sure to set a good password. Don't forget it. Be your own bank.

When using `aquachain.exe account new`, (or from within the AQUA console: `personal.newAccount()`), your wallet private key is encrypted with a pass phrase and saved in your "keystore" directory. 

Your public address is printed after creating an account. If using `account new` you will see something like:

```
Your new account is locked with a password. Please give a password. Do not forget this password.
Passphrase: 
Repeat passphrase: 
Address: {1a7a0c0fd8d138f132b6a2ce22a715abebc16742}
```

Add `0x` and that is your address. Like this: `0x1a7a0c0fd8d138f132b6a2ce22a715abebc16742`

Once you are mining, see [Wallet](Wallet) for more information about using the wallet.

Download the [aquacppminer](https://bitbucket.org/cryptogone/aquacppminer/downloads) tool.

### Command for mining

Choose a pool from those listed on [pool status](https://aquacha.in/status/miners) or [aquachain.github.io](https://aquachain.github.io) or check our bitcoin talk [ANN](https://bitcointalk.org/index.php?topic=3138231.new#new) for newer ones.

Replace `pool.aquachain-foundation.org:8888` with the chosen pool and port configuration.

#### CPU

Pool mining with aquaminer command (now outdated, use for testing):

See https://github.com/aquanetwork/aquachain/issues/27

`./aquaminer.exe -r 1s -F http://pool.aquachain-foundation.org:8888/<address>/<worker>`

`-t` flag for number of cpu (default all)

`./aquaminer.exe -r 1s -F http://pool.aquachain-foundation.org:8888/<address>/<worker>`

### Pools:

These are the currently known pools, add to this list if one is discovered!

  * http://pool.aquachain-foundation.org
  * https://aquacha.in
  * https://aqua.signal2noi.se/
  * https://aquapool.rplant.xyz


## Solo mining:

Please consider running a [full node](Full-Node) while you mine.

**Don't solo mine unless you are running a pool, or have lots of rigs.**

Be sure to **wait and sync before mining**.  It doesn't take long.

To reduce orphan blocks, also be sure to **have peers** and check a block explorer to see the current block number and hash.

Compare, see that you are fully synced. Then, start mining with `miner.start()` or `miner.start(2)` to limit threads (to 2 for example).

You can solo mine with the aquaminer command by starting your full node with the -mine flag (and consider the -aquabase flag so your solo-miner doesnt need to hold a key)

### Solo farm

This assumes your AQUA node will be running from LAN 192.168.1.3, with other workers on the same lan.

NODE: `aquachain.exe -keystore nokeys -rpc -rpcaddr 192.168.1.3 -aquabase 0x3317e8405e75551ec7eeeb3508650e7b349665ff`

WORKERS: `aquaminer.exe -f http://192.168.1.3:8543 -t <NUM-OF-CPU> -r 3s`

Also consider running [open aquachain pool](https://github.com/aquachain/open-aquachain-pool)

**Coinbase**

If you create an account with `aquachain.exe account new`, your _coinbase_ (where the mining rewards go) is the first account created (_account[0]_)

**To change this**, use the `-aquabase` flag or this AQUA console command:

```
miner.setAquabase('0x3317e8405e75551ec7eeeb3508650e7b349665ff')
```

**or in your *.bat* file:**

**MINING GUIDE**

SOLO MINE:
```
start aquachain-1.5.5.exe -aquabase '0x3317e8405e75551ec7eeeb3508650e7b349665ff' -rpc console
timeout /t 30
start aquaminer-0.4.exe -r 1s -F http://127.0.0.1:8543

```

### CPU Benchmarks

See `#hashrate-reports` channel for many more: https://discord.gg/feEUajj

  * i7 6700k ~ 150KH/s

add to this list

```
i3 	28.89 KH 	26.84 KH 	1 minute ago
i5 	137.78 KH 	122.15 KH 	1 minute ago
X4 620 	33.33 KH 	25.92 KH 	2 minutes ago
```

  * Raspberry Pi (first generation) 150 H/s :face_with_head_bandage: 
