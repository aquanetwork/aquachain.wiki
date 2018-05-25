
## Pool mining:

For solo mining, scroll down a bit.

### Create new wallet

Grab [aquachain.exe](https://github.com/aquanetwork/aquachain/releases/tag/1.5.5) (or `aquachain` mac/linux)

`aquachain.exe account new` (console wallet)

or 

`aquachain.exe paper` (not password encrypted)

Make sure to set a good password. Don't forget it.

Download the [aquaminer](https://github.com/aquanetwork/aquachain/releases/tag/1.5.5) tool.

### Command for mining

#### CPU

Pool mining with aquaminer command:

`./aquaminer.exe -r 1s -F http://pool.aquachain-foundation.org:8888/<address>/<worker>`

### Pools:

These are the currently known pools, add to this list if one is discovered!

  * http://pool.aquachain-foundation.org
  * https://aqua.signal2noi.se/
  * https://aquapool.rplant.xyz

Please consider running a [full node](Full-Node) while you mine.

## Solo mining:

**Don't solo mine unless you are running a pool, or have lots of rigs.**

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

**MINING GUIDE**

SOLO MINE:
```
start aquachain-1.5.5.exe -aquabase '0x3317e8405e75551ec7eeeb3508650e7b349665ff' -rpc console
timeout /t 30
start aquaminer-0.4.exe -r 1s -F http://127.0.0.1:8543

```



### CPU Benchmarks

See `#hashrate-reports` channel for many more: https://discord.gg/6eqCg2T

  * i7 6700k ~ 150KH/s

add to this list

```
i3 	28.89 KH 	26.84 KH 	1 minute ago
i5 	137.78 KH 	122.15 KH 	1 minute ago
X4 620 	33.33 KH 	25.92 KH 	2 minutes ago
```

  * Raspberry Pi (first generation) 150 H/s :face_with_head_bandage: 
