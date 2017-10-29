### Install & Configure SSLH
Share port 443 ssh e ssl

1. sudo apt-get install libwrap0-dev libconfig8-dev
2. git clone https://github.com/astiob/sslh.git
3. cd sslh
4. make
5. sudo cp sslh-fork /usr/local/sbin/sslh
6. sudo cp basic.cfg /etc/sslh.cfg
7. sudo cp scripts/etc.init.d.sslh /etc/init.d/sslh
8. sudo make install
9. sudo cp scripts/etc.init.d.sslh /etc/init.d/sslh
10 sudo nano /etc/init.d/sslh:
   PREFIX=/usr
11. update-rc.d sslh defaults

https://github.com/astiob/sslh