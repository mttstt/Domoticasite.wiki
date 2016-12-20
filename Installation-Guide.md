# Install Guide

## Meteor (universal fork on Meteor 1.3.4)


#### Get Meteor universal (e.g. into your $HOME):

    cd $HOME
    git clone --depth 1 https://github.com/4commerce-technologies-AG/meteor.git
#### Check installed version:

    $HOME/meteor/meteor --version

## Migrate a Meteor-Kitchen (V0.9.73) project to raspberry

* Create your site on http://www.meteorkitchen.com/
* Download your app.json file
* Create your site outside Raspberry (meteor-kitchen is not working on Raspberry), for examble on Windows:

    `meteor-kitchen ./<name-app>.json ./<destination-dir> --meteor-release 1.3.4.1`

* Remove .meteor/local directory
* Remove .meteor/versions file
* Copy your created site on Raspberry
* cd in your dir and make:

    `meteor npm install pi-gpio`

    `meteor npm install wiring-pi`

    `meteor npm install git+https://github.com/HardwareProjects/node-dht-sensor.git`

* Make these configurations in order to avoid root profile:
    http://wiringpi.com/wiringpi-update-to-2-29/

* Uncomment rows on server/server.js
* cd in your dir and make:

    `nohup ../meteor/meteor --settings ../production-settings.json  --release 1.3.4.1`

* wait and wait (2,5 hours and more)
* go to http://localhost:3000
* remember update settings.json