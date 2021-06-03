Run a debug SMTP server that will accept incoming emails (assuming an MX record was set):

```shell
python -m smtpd -dc DebuggingServer 0.0.0.0:25
```