### Configuration 
/mods-enables/alias.conf

    Alias "/dump1090/data" "/run/dump1090-mutability"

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
