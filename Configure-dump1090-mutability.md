### Install dump1090-mutability
Required:
* Raspberry
* Apache 2.4

Instructions:
    * sudo apt-get install libusb-1.0-0-dev librtlsdr-dev
    * sudo wget https://github.com/mutability/dump1090/releases/download/v1.14/dump1090-mutability_1.14_armhf.deb
    * Make /etc/modprobe.d/raspi-blacklist.conf
        blacklist dvb_usb_rtl28xxu 
        blacklist rtl2832 
        blacklist rtl2830

Links:
* _http://podtynnyi.com/2015/10/11/installing-rtlsdr-on-raspberry-pi-2/_
* _https://blackswan.ch/archives/567_
* _https://forum.planefinder.net/threads/raspberry-pi-b-rpi2-rpi3-installation-instructions-for-raspbian-dump1090-data feeder.241/_

 


### Configuration dump1090-mutability

Add the following lines in /mods-enables/alias.conf:

    Alias "/data" "/run/dump1090-mutability"
    <Directory "/run/dump1090-mutability">
          Require all granted
    </Directory>

    Alias "/dump1090" "/usr/share/dump1090-mutability/html"
    <Directory "/usr/share/dump1090-mutability/html">
           Options Indexes FollowSymLinks MultiViews
           AllowOverride None
           Require all granted
           DirectoryIndex gmap.html
    </Directory>