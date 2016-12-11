# Install Guide

## Meteor (universal fork on Meteor 1.3.4)


#### Get Meteor universal (e.g. into your $HOME):

    cd $HOME
    git clone --depth 1 https://github.com/4commerce-technologies-AG/meteor.git
#### Check installed version:

    $HOME/meteor/meteor --version

## Migrate a Meteor-Kitchen (V0.9.73) project to raspberry

* Register on http://www.meteorkitchen.com/
* Create your site 
* Download your app.json file
* Create your site on other system (no Raspberry):
* `meteor-kitchen ./<app Name>.json ./<dir Destination> --meteor-release 1.3.4.1`
* Copy your created site on Raspberry
* Remove .meteor/local directory
* Remove .meteor/versions file
* Edit .meteor/release and enter desidered version 1.3.4
* Edit .meteor/packages file: remove version info from all packages, for example:

Original file:

    meteor-base@1.0.4             # Packages every Meteor app needs to have
    mobile-experience@1.0.4       # Packages for a great mobile UX
    mongo@1.1.12                   # The database Meteor supports right now
    blaze-html-templates@1.0.4    # Compile .html files into Meteor Blaze views
    reactive-var@1.0.10            # Reactive variable for tracker
    jquery@1.11.9                  # Helpful client-side library
    tracker@1.1.0                 # Meteor's client-side reactive programming library
    ...
You need to remove @ symbol and version number after it, so your file should look like this:

    meteor-base             # Packages every Meteor app needs to have
    mobile-experience       # Packages for a great mobile UX
    mongo                   # The database Meteor supports right now
    blaze-html-templates    # Compile .html files into Meteor Blaze views
    reactive-var            # Reactive variable for tracker
    jquery                  # Helpful client-side library
    tracker                 # Meteor's client-side reactive programming library
    ...
* comment meteor-shell
* Cd in your dir and make meteor
* wait and wait (2 hours and more)
* go to http://localhost:3000
* meteor add maazalik:highcharts-gauge
* remember update settings.json
