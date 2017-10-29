### Install & Configure SSLH
Share port 443 ssh e ssl

1. sudo apt-get install libwrap0-dev libconfig8-dev
2. git clone https://github.com/astiob/sslh.git
3. cd sslh
4. make
5. sudo make intsall
6. sudo cp scripts/etc.init.d.sslh /etc/init.d/sslh
7. update-rc.d sslh defaults

https://github.com/astiob/sslh