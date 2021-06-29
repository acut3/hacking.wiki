Here we'll configure a bind9 server for the `acut3.xyz` zone. The zone will be updatable dynamically, either locally with `nsupdate -l` or using a TSIG key. 

# Initial Configuration

1. Install bind9: `sudo apt install bind9`
1. Edit `/etc/bind/named.conf.options` to disable transfer and recursion:
    ```
    options {
        directory "/var/cache/bind";

        recursion no;
        allow-transfer { none; };

        allow-query { any; };

        dnssec-validation auto;

        auth-nxdomain no;
        listen-on { any; };
        listen-on-v6 { any; };
    };
    ```
1. Declare a new zone file in `/etc/bind/named.conf.local`. To allow dynamic updates, the zone file must be located a directory that is writable by the bind9 process. Since Ubuntu uses `apparmor` (see `/etc/apparmor.d/usr.sbin.named`), we'll put the zone file in the `/usr/lib/bind/` directory, rather than the read-only `/etc/bind/` directory:
   ```
   include "/etc/bind/rndc.key";

   zone "acut3.xyz" {
         type master;
         file "/var/lib/bind/db.acut3.xyz";
         update-policy {
               grant local-ddns zonesub any;
               grant rndc-key zonesub any;
         };
   };
   ```
   The `/etc/bind/rndc.key` file is generated with `rndc-confgen`.

1. Create an initial `/var/lib/bind/db.acut3.xyz` zone file:
    ```
    $TTL    120
    @       IN      SOA     acut3.xyz. root.acut3.xyz. (
                            106         ; Serial
                         604800         ; Refresh
                          86400         ; Retry
                        2419200         ; Expire
                         604800 )       ; Negative Cache TTL
    ;
    ns1              IN      A       52.202.182.111
    ns2              IN      A       52.202.182.111
    *                IN      A       52.202.182.111
    @                IN      A       52.202.182.111
    @                IN      NS      ns1.acut3.xyz.
    @                IN      NS      ns2.acut3.xyz.
    ```

Note that the zone file will be modified with each dynamic update. Updates don't make their way to the zone file immediately though; they are written to a binary journal file (`/var/lib/bind/db.acut3.xyz.jnl`) and synced to the zone file periodically.

# Dynamic Updates

Dynamic updates can be made using the `nsupdate -l` command.

For example, to make `rebind.acut3.xyz` point to `169.254.169.254` with a 0 TTL:

```sh
echo <<EOF | sudo nsupdate -l
del rebind.acut3.xyz
add rebind.acut3.xyz 0 IN A 169.254.169.254
send
EOF
```

Make it point back to the normal address with a 0 TTL:

```sh
echo <<EOF | sudo nsupdate -l
del rebind.acut3.xyz
add rebind.acut3.xyz 0 IN A 52.202.182.111
send
```

# Dump

```
sudo rndc dumpdb -zones
```

Zones are dumped to `/var/cache/bind/named_dump.db`

# Email

Add an MX record and the matching SPF for `acut3.xyz`:

```sh
cat <<EOF | sudo nsupdate -l
add acut3.xyz 120 IN TXT "v=spf1 -all"
add acut3.xyz 120 IN MX 10 smtp.acut3.xyz
send
EOF
```