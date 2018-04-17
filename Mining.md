## GPU Mining software (good for mining before block 22800)

[ethminer 0.11](https://github.com/ethereum-mining/ethminer/releases/tag/v0.11.0)

[ethminer 0.13](https://github.com/ethereum-mining/ethminer/releases/tag/v0.13.0)

There have been reports that ethminer 0.14 is not compatible for some reason.

## Pool mining:

Create a new account with `aquachain.exe account new` (console wallet) or `aquachain.exe paper` (long term hodl)

Make sure to set a good password

Please consider running a [full node](Full-Node) while you mine! It helps everyone stay synced and creates network strength!

### Command for mining

#### CPU

For solo mining, scroll down a bit.

Pool mining with aquaminer command:
`./aquaminer -F http://pool.aquachain-foundation.org:8888/<address>/<worker>`

#### GPU (up to block 22800)

AMD cards:

`ethminer.exe -F http://aquachain-1.aquanetwork.co:19998/<address>/<worker> -G --farm-recheck 200`

Nvidia cards:

`ethminer.exe -F http://aquachain-1.aquanetwork.co:19998/<address>/<worker> -U --farm-recheck 200`

### Pools:

These are the currently known pools, add to this list if one is discovered!

aerthpool: http://pool.aquachain-foundation.org

protopool: http://pool.aquachain.net

Comining: http://comining.io/

## Solo mining:

Be sure to **wait and sync before mining**.  It doesn't take long.

Also be sure to **have peers** and check a block explorer to see the current block number and hash.

Compare, see that you are fully synced. Then, start mining with `miner.start()` or `miner.start(2)` to limit threads. 

You can solo mine with the aquaminer command by starting your full node with the -rpc flag (and consider the -aquabase flag)

One window: `aquachain.exe -rpc -aquabase 0xc0dec0de`

Another window: `aquaminer.exe -t <n> -r 3s`

**Coinbase**

If you create an account with `aquachain.exe account new`, your _coinbase_ (where the mining rewards go) is the first account created (_account[0]_)

**To change this**, use this AQUA console command:

```
miner.setAquabase('0x3317e8405e75551ec7eeeb3508650e7b349665ff')
```

**or in your *.bat* file:**

```

start aquachain-gpu.exe -aquabase '0x3317e8405e75551ec7eeeb3508650e7b349665ff' -rpc console
timeout /t 30
start ethminer.exe -v 8 -F http://127.0.0.1:8543

```
