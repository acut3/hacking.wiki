# HTTPS

## Obtaining Signed Certificates

A signed X.509 certificate can be obtained from [Let's Encrypt](https://letsencrypt.org/) using the `certbot` tool.

1. Install `certbot`
    ```shell
    # apt-get install certbot
    ```
1. Generate the signed certificates

    To verify that the requested names really point to the local system, `certbot` will temporarily write a random, secret key to `{DocumentRoot}/.well-known/acme-challenge/{RandomFileName}`, download it from letsencrypt's machines using each of the requested subject names, and verify that the secret key inside the file is the expected one. That means the requested names must point to your local Apache server. If for example you have any CNAME pointing to an external service, you will need to temporarily make them point to your server while `cerbot` is validating them.

    ```shell
    # certbot certonly --apache --email abc@lmn.xyz -d acut3.xyz,www.acut3.xyz[,...]
    ```
    The certificates are saved to `/etc/letsencrypt/archive/acut3.xyz/`, and symlink to the latest version will be created under `/etc/letsencrypt/live/acut3.xyz/`.

## Configuring Apache for SSL

1. Enable the SSL module
    ```shell
    # a2enmod ssl
    ```
1. Enable the default virtual site for port 443:
    ```shell
    # a2ensite default-ssl.conf
    ```

1. Edit `/etc/apache2/sites-enabled/default-ssl.conf` and change the following two lines to make Apache use the newly generated certificates:
    ```
    SSLCertificateFile    /etc/letsencrypt/live/acut3.xyz/fullchain.pem
    SSLCertificateKeyFile /etc/letsencrypt/live/acut3.xyz/privkey.pem
    ```
1. Restart Apache
    ```
    # systemctl restart apache2.service
    ```