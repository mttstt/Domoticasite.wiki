* Problem Mongodb on raspberry

   The last version of mongodb running on raspberry is 2.4.6, because of raspberry is a 32-bit OS on ARM cpu.
   Raspberry Pi-2 has ARM7 but Raspian OS is compiled for ARM6.

   So you can use the version compiled from by meteor/4commercial and modify scripts (see belowe).

* Clone meteor

    git clone -b "release-1.5.2.2" https://github.com/mttstt/meteor.git

