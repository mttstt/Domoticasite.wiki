## Hacking

Modify files in order to avoid "Unable find npm package" problem:

    mv /home/pi/Domoticasite-node/programs/server/npm/node_modules/wiring-pi/build/Release/wiringPi.node /home/pi/Domoticasite-node/programs/server/npm/node_modules/wiring-pi/build/Release/wiringPi
 
    mv /home/pi/Domoticasite-node/programs/server/npm/node_modules/node-dht-sensor/build/Release/node-dht-sensor.node /home/pi/Domoticasite-node/programs/server/npm/node_modules/node-dht-sensor/build/Release/node-dht-sensor
   

## Forever

From http://stackoverflow.com/questions/25677701/how-to-run-meteor-forever-and-is-it-good-using-3rd-party-database

    cd my-project-meteor
    meteor bundle --directory ../my-project-node
    cd ../my-project-node/programs/server
    npm install

oppure ???
meteor build --settings ../production-settings.json --architecture=os.linux.x86_64 --directory ../Domoticasite-node

    # -g means globally : give access to forever to all users on the system
    sudo npm install -g forever

    forever start my-project-node/main.js

(supposed /etc/enviroments correctly configured)

    forever stop my-project-node/main.js


###/etc/enviroment

export WIRINGPI_GPIOMEM=1
PORT=443
MONGO_URL=mongodb://localhost/Domoticasite
ROOT_URL=https://matteosetti.noip.me


### /etc/profile.d/METEOR_SETTINGS.sh
export METEOR_SETTINGS=$(cat /home/pi/production-settings.json)

