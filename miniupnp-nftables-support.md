## Summary
Currently miniupnpd is under develop to support nftables which will be replaced with iptables. This wiki contains how to build miniupnpd with nftables code.


## How to Build
```shell
$ cd miniupnp/miniupnpd
$ make -f Makefile.linux_nft config.h
$ make -f Makefile.linux_nft
```

Please add miniupnpd chain and corresponding rules in your nftable rules.
```text
define ext_if = eth0
table ip nat {
        chain prerouting {
                 type nat hook prerouting priority -150;
                 iif $ext_if jump miniupnpd
        }
        chain postrouting {
                 type nat hook postrouting priority -150;
                 oif $ext_if jump miniupnpd-pcp-peer
        }

        chain miniupnpd {
        }

        chain miniupnpd-pcp-peer {
        }
}
table ip filter {
        chain input {
                 type filter hook input priority 0;
        }

        chain forward {
                 type filter hook forward priority 0;
                 iif $ext_if oif != $ext_if jump miniupnpd
        }

        chain output {
                 type filter hook output priority 0;
        }

        chain miniupnpd {
        }
}
```

## Current Status
Currently supports following features:
- Port forwarding 
- SNAT 
