# Install Guide

## Meteor (universal fork on Meteor 1.3.4)


#### Get Meteor universal (e.g. into your $HOME):

    cd $HOME
    git clone --depth 1 https://github.com/4commerce-technologies-AG/meteor.git
#### Check installed version:

    $HOME/meteor/meteor --version

## Create site with meteor-kitchen - http://www.meteorkitchen.com  (V0.9.73)

* Download domoticasite.json created with meteor-kitchen
* Create the project outside Raspberry (meteor-kitchen is not working on Raspberry), for example on Windows:

    `meteor-kitchen domoticasite.json Domoticasite --meteor-release 1.3.4.1`

* Delete /Domoticasite/.meteor/local directory
* Delete /Domoticasite/.meteor/versions file
* Uncomment rows on /Domoticasite/server/server.js
* Copy the project on Raspberry
* Cd in the Domotica dir and make:

    `meteor npm install --save wiring-pi`

    `meteor npm install --save git+https://github.com/HardwareProjects/node-dht-sensor.git`

* Apply the following instructions in order to avoid root profile:

    `http://wiringpi.com/wiringpi-update-to-2-29/`

* Cd in the Domoticasite dir and make:

    `nohup meteor --settings ../production-settings.json &`

* Wait and wait (the first time 2,5 hours)
* Go to http://localhost:3000

#### In order to use auth google module
* Add the following row in /env/enviroment:

    `ROOT_URL=http://matteosetti.noip.me:3000`
* Modify the URI redirection in https://console.developers.google.com

