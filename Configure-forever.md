#### Hacking

Modify files in order to avoid "Unable find npm package" problem:

* /Domoticasite/node_modules/wiring-pi/lib/exports.js

     module.exports = require('../build/Release/wiringPi'); => module.exports = require('../build/Release/wiringPi.node');

* /home/pi/Domoticasite/node_modules/node-dht-sensor/package.json

     ...
      "main": "./build/Release/node_dht_sensor", =>  "main": "./build/Release/node_dht_sensor.node",
     ...


## Forever

From http://stackoverflow.com/questions/25677701/how-to-run-meteor-forever-and-is-it-good-using-3rd-party-database

    cd my-project-meteor
    meteor build --architecture=os.linux.x86_64 --directory ../Domoticasite-node
    cd ../my-project-node/programs/server
    npm install
    npm install git+https://github.com/HardwareProjects/node-dht-sensor.git --save (trick)



    # -g means globally : give access to forever to all users on the system
    sudo npm install -g forever

    forever start my-project-node/main.js

(supposed /etc/enviroments correctly configured)

    forever stop my-project-node/main.js


###/etc/enviroment

    export WIRINGPI_GPIOMEM=1
    PORT=3000
    MONGO_URL=mongodb://localhost/Domoticasite
    ROOT_URL=https://matteosetti.noip.me


### /etc/profile.d/METEOR_SETTINGS.sh
    export METEOR_SETTINGS=$(cat /home/pi/production-settings.json)

