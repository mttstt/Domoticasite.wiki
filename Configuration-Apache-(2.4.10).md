### Configuration dump1090-mutability


### Configuration http 
/sites-enables/000-default.conf

### Configuration https

/sites-enables/default-ssl.conf

    <IfModule mod_ssl.c>
        <VirtualHost _default_:4443>
                ServerName matteosetti.noip.me
                ServerAdmin mtt_stt@yahoo.it
                ErrorLog ${APACHE_LOG_DIR}/error.log
                CustomLog ${APACHE_LOG_DIR}/access.log combined

                SSLEngine on
                SSLProxyEngine On
                ProxyRequests Off

                SSLCertificateFile /etc/letsencrypt/live/matteosetti.noip.me/cert.pem
                SSLCertificateKeyFile /etc/letsencrypt/live/matteosetti.noip.me/privkey.pem
                SSLCertificateChainFile /etc/letsencrypt/live/matteosetti.noip.me/chain.pem
                SSLCACertificatePath /etc/ssl/certs/

              ProxyPass /websocket ws://localhost:3000/websocket
              ProxyPassReverse /websocket ws://localhost:3000/websocket

              ProxyPassMatch ^/sockjs/(.*)/websocket ws://localhost:3000/sockjs/$1/websocket
              ProxyPass / http://localhost:3000/
              ProxyPassReverse / http://localhost:3000/

              BrowserMatch "MSIE [2-6]" \
                   nokeepalive ssl-unclean-shutdown \
                   downgrade-1.0 force-response-1.0
              # MSIE 7 and newer should be able to use keepalive
              BrowserMatch "MSIE [17-9]" ssl-unclean-shutdown

        </VirtualHost>
    </IfModule>
