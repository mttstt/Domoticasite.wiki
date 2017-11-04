### Install mongodb

    sudo apt-get install mongodb

Configure /etc/mongodb.conf
 
    bind_ip = 127.0.0.1,192.168.1.132
    port = 27017

### Problem Mongodb on raspberry

   The last version of mongodb running on raspberry is 2.4.6, because of raspberry is a 32-bit OS on ARM cpu.
   Raspberry Pi-2 has ARM7 but Raspian OS is compiled for ARM6.

### How install meteor V.1.5.2.2

    mkdir meteor
    git clone -b "release-1.5.2.2" https://github.com/mttstt/meteor.git
    cd meteor ./script/generate-dev-bundle.sh > out.log 2>&1 &
    ./meteor > out2.log 2>&1 &

#### Modify .bashrc:

    alias meteor='$HOME/meteor/meteor'

#### Check installed version:

    meteor --version

### Install npm

    sudo apt-get install npm


