Running a full node is easy. Just run aquachain, and make sure you can accept incoming connections on port `21303` (default aquachain port).


### Linux VPS

The `-datadir` can be removed for default datadir.

The `-nat` and `-identity` should be modified to your external IP, and node name.

`nohup ./aquachain-1.5.3-linux-amd64 --datadir $HOME/AquachainData --nat='extip:123.123.123.123' --identity nodename --maxpeers 200 daemon >> aqua.log 2>&1`

iptables rules for allow 21303 tcp/udp

```
/usr/sbin/iptables -A INPUT -ptcp --dport 21303 -j ACCEPT
/usr/sbin/iptables -A INPUT -pudp --dport 21303 -j ACCEPT
```

### UPNP

One easy, fast way is to enable UPNP in your router.

Allow **UPNP** in your router settings, _enable_ and _apply changes_ (go to 192.168.1.1 and log in)

Then, run the _aquachain_ command.

`aquachain.exe`

![dlink how to](http://sim.dlink.ca/images/faqs/How_do_I_disable_upnp_on_my_dir_series_router/Step3.jpg)

![linksys how to](https://blog.varonis.com/wp-content/uploads/2016/10/router-upnp.jpg)

