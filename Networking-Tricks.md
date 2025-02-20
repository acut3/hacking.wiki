Three ways of tunneling between TCP and a Unix socket:
```sh
socat TCP-LISTEN:1337,fork,bind=127.0.0.1 UNIX-CONNECT:/run/docker.sock
ncat -kl 127.0.01 1337 -c 'ncat -U /run/docker.sock'
ssh -L 1337:/run/docker.sock root@localhost
```

## tshark

List all source IPs sorted by number of occurrence, with their count:
```sh
tshark -r bb1_002.pcap -T fields -e ip.src | sort | uniq -c | sort -nk1
```