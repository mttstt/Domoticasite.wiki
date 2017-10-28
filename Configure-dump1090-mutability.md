### Install dump1090-mutability
Required:
* Raspberry
* Apache 2.4
* dump1090-mutability

_https://forum.planefinder.net/threads/raspberry-pi-b-rpi2-rpi3-installation-instructions-for-raspbian-dump1090-data-feeder.241/#post-2475_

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