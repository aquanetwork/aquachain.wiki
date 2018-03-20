Be sure to **wait and sync before mining**.  It doesn't take long.

Also be sure to **have peers** and check a block explorer to see the current block number and hash.

**Coinbase**

If you create an account with `aquachain.exe account new`, your _coinbase_ (where the mining rewards go) is the first account created (_account[0]_)

**To change this**, use this AQUA console command:

```
miner.setAquabase('0x3317e8405e75551ec7eeeb3508650e7b349665ff')
```

**or in your *.bat* file:**

```

start aquachain-gpu.exe -aquabase '0x3317e8405e75551ec7eeeb3508650e7b349665ff' -rpc -rpcvhosts='*' -rpcapi="aqua,eth" console
timeout /t 30
start ethminer.exe -v 8 -F http://127.0.0.1:8543

```
