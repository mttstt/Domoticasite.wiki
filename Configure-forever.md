## Modify files in order to avoid "Unable find npm package" problem:

* /home/pi/Domoticasite/node_modules/wiring-pi/lib

    `module.exports = require('../build/Release/wiringPi.node');`

* /home/pi/Domoticasite/node_modules/node-dht-sensor  
    `"main": "./build/Release/node_dht_sensor.node",`

    `"name": "node-dht-sensor.node",`


## Forever

From http://stackoverflow.com/questions/25677701/how-to-run-meteor-forever-and-is-it-good-using-3rd-party-database

    cd my-project-meteor
    meteor bundle --directory ../my-project-node
    cd ../my-project-node/programs/server
    npm install


    # -g means globally : give access to forever to all users on the system
    sudo npm install -g forever

    forever start my-project-node/main.js

(supposed /etc/enviroments correctly configured)

    forever stop my-project-node/main.js


