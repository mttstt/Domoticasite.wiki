### Install & Configure SSLH
Share port 443 ssh e ssl

    sudo apt-get install libwrap0-dev libconfig8-dev
    git clone https://github.com/astiob/sslh.git
    cd sslh
    make
    sudo cp sslh-fork /usr/local/sbin/sslh
    sudo cp basic.cfg /etc/sslh.cfg
    sudo cp scripts/etc.init.d.sslh /etc/init.d/sslh
    sudo make install
    sudo cp scripts/etc.init.d.sslh /etc/init.d/sslh
    sudo nano /etc/init.d/sslh:
       PREFIX=/usr
    update-rc.d sslh defaults

https://github.com/astiob/sslh