Assuming Ubuntu on AWS.

# Obtaining Signed Certificates

A signed X.509 certificate can be obtained from [Let's Encrypt](https://letsencrypt.org/) using the `certbot` tool.

1. Install `certbot`
    ```shell
    apt-get install certbot
    ```
1. Generate the signed certificates

    To verify that the requested names really point to the local system, `certbot` will temporarily write a random, secret key to `{DocumentRoot}/.well-known/acme-challenge/{RandomFileName}`, download it from letsencrypt's machines using each of the requested subject names, and verify that the secret key inside the file is the expected one.

    ```shell
    certbot certonly --apache --email your.email@something.com -d acut3.xyz,www.acut3.xyz[,...]
    ```
    The certificates are saved to `/etc/letsencrypt/archive/acut3.xyz/`, and symlink to the latest version will be created under `/etc/letsencrypt/live/acut3.xyz/`.

# Obtaining Signed Wildcard Certificates

To obtain a wildcard certificate, `certbot`'s DNS challenge must be used instead of the web server challenge used above. Auto-renewal is only possible if the DNS accept dynamic updates (see [[Setting up a DNS Server]]) and a TSIG key is provided to `certbot`.

1. Install the `dns-rfc2136` plugin:

   ```shell
   apt install python3-certbot-dns-rfc2136
   ```

1. Create a `/etc/letsencrypt/rfc2136.ini` file and give it `640` permissions:

   ```
   # Target DNS server
   dns_rfc2136_server = 127.0.0.1
   # Target DNS port
   dns_rfc2136_port = 53
   # TSIG key name
   dns_rfc2136_name = rndc-key
   # TSIG key secret
   dns_rfc2136_secret = YOUR_TSIG_KEY
   # TSIG key algorithm
   dns_rfc2136_algorithm = HMAC-SHA256
   ```

1. Run `certbot`:

   ```shell
   certbot certonly --dns-rfc2136 \
                    --dns-rfc2136-credentials /etc/letsencrypt/rfc2136.ini \
                    --dns-rfc2136-propagation-seconds 180 \
                    --email your.email@something.com \
                    -d 'acut3.red,*.acut3.red,*.ipv6.acut3.red'
   ```

# Configuring Apache for SSL

1. Enable the SSL module
   ```shell
   a2enmod ssl
   ```
1. Enable the default virtual site for port 443:
   ```shell
   a2ensite default-ssl.conf
   ```

1. Edit `/etc/apache2/sites-enabled/default-ssl.conf` and change the following two lines to make Apache use the newly generated certificates:
   ```
   SSLCertificateFile    /etc/letsencrypt/live/acut3.xyz/fullchain.pem
   SSLCertificateKeyFile /etc/letsencrypt/live/acut3.xyz/privkey.pem
   ```
1. Restart Apache
   ```shell
   systemctl restart apache2.service
   ```