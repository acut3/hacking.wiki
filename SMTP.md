Run a debug SMTP server that will accept incoming emails (assuming an MX record was set):

```shell
python -m smtpd -dc DebuggingServer 0.0.0.0:25
```

Or, since smtpd was removed from python 3.12:

```shell
sudo aiosmtpd -ndl 0.0.0.0:25
```