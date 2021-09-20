Tunnel between TCP and Unix socket:
```sh
socat TCP-LISTEN:1337,fork,bind=127.0.0.1 UNIX-CONNECT:/run/docker.sock
```

Same thing, using `ncat`:
```sh
ncat -kl 127.0.01 1337 -c 'ncat -U /run/docker.sock'
```