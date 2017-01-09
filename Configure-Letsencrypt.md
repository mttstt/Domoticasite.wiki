#### Renew certificate
    $ ./home/pi/letsencrypt/letsencrypt-auto -d matteosetti.noip.me --apache -m mtt_xxx@yahoo.it --redirect --agree-tos --renew-by-default

#### With crontab

    0 5 1 * * /path/to/somewhere/letsencrypt-auto -d MY_DOMAIN1 -d MY_DOMAIN2 --apache -m MY_EMAIL --redirect --agree-tos --renew-by-default > /dev/null 2>&1

#### There are problem with sslh:

    https://github.com/certbot/certbot/issues/341 