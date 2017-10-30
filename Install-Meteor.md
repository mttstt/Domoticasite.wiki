### Install meteor for Raspberry
With the following instructions you will be able create Domoticasite and install it on Raspberry.

## Prepare the system
* sudo apt-get update
* sudo apt-get upgrade
* sudo reboot

## Install git
sudo apt-get install git


## Meteor onRaspberry
I used Universal fork on Meteor 1.3.4.1

#### Get Meteor universal (e.g. into your $HOME):

    cd $HOME
    git clone --depth 1 https://github.com/4commerce-technologies-AG/meteor.git

#### Modify .bashrc:

    alias meteor='$HOME/meteor/meteor'

#### Check installed version:

    meteor --version
