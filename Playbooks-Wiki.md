### Alexa Pi Vending Machine
Housed in the [venduino](http://www.retrobuiltgames.com/diy-kits-shop/venduino/) laser cut wood case there are 5 buttons (4 on the front one on the back), 12 RGB LEDs, 4 continuous rotation servos, an Adafruit servo driver board, a Nokia LCD and a USB CM108 microphone.

![Alexa Pi Vending ](https://garthvh.com/assets/img/ansible/alexa_pi_vending.jpg)

The playbook will prompt you for the following items during setup:

+ Amazon ProductID
+ Amazon ClientID
+ Amazon ClientSecret

This playbook will:

+ Update and Upgrade apt packages
+ Configure boot/config.txt values
+ Download build and install various required libraries for the screen, lights and servos
+ Download and configure with prompt data the Amazon Alexa setup script


### AstroPi - Raspbian Pixel Image
Playbook to set up an AstroPi, this playbook will complete all the steps in the software setup from the [tutorial](https://www.raspberrypi.org/learning/astro-pi-flight-case/worksheet2/) this script will:

+ Update and Upgrade apt packages
+ Configure boot/config.txt values
+ Download the astropi-keys.dtbo file
+ Download astro pi python test file

![AstroPi](https://garthvh.com/assets/img/ansible/astropi.jpg)

You can run the playbook with the following command:

    ansible-playbook -i ~/ansible/hosts playbooks/setup-astropi.yml

### Clusterhat Nodes - Node Images downloaded from [ClusterHat.com](http://clusterhat.com)
Playbook to update nodes in the Clusterhat after writing the SD card, this script will:

+ Expand the filesystem
+ Set Internationalization Options
+ Update and Upgrade apt packages

![ClusterHAT](https://garthvh.com/assets/img/ansible/clusterhat.jpg)

You can run the playbook with the following command:

    ansible-playbook -i ~/ansible/hosts playbooks/setup-clusterhat-nodes.yml

### Mini Nes - RetroPie Image
+ Update and Upgrade apt packages
+ Configure option values in /boot/config.txt file.
    * Audio
    * GPU Memory Split
    * HDMI Screen Settings
+ Configure option values in /etc/rc.local file.

![Mini SNES](https://garthvh.com/assets/img/ansible/mini_snes.jpg)

You can run the playbook with the following command:

    ansible-playbook -i ~/ansible/hosts playbooks/setup-mini-snes.yml

### Motion Security Camera - Raspbian Lite Image
Installs motion dependancies and installs the raspberry pi specific motion binary.

![Pi Cam](https://garthvh.com/assets/img/ansible/picam.jpg)

You can run the playbook with the following command:

    ansible-playbook -i ~/ansible/hosts playbooks/setup-camera-motion.yml

### Pi-Cade - RetroPie Image
Complete setup playbook for the Pi-Cade.

![Pi-Cade](https://garthvh.com/assets/img/ansible/pi-cade.jpg)

+ Update and Upgrade apt packages
+ Configure option values in /boot/config.txt file.
    * Audio
    * GPU Memory Split
    * HDMI Screen Settings
    * USB current for screen
+ Setup [Adafruit Retrogame](https://github.com/adafruit/Adafruit-Retrogame) for GPIO Joystick and buttons
    + Download and Install
    + Set retrogame permissions
    + Put the appropriate retrogame.cfg file in place
    + Set up Retrogame UDEV rule
    + Configure /etc/rc.local

You can run the playbook with the following command:

    ansible-playbook -i ~/ansible/hosts playbooks/setup-retropie-pi-cade.yml

Audio
    lsusb
    dmesg | grep C-Media
    aplay -1
    sudo nano /usr/share/alsa/alsa.conf

### PIX-E Gif Camera - Raspbian Lite Image

Runs all of the software steps from the [PIX-E Gif Camera](https://community.makezine.com/share/nick-brewer/pix-e-gif-camera-323965) tutorial at make.

![PIX-E](https://garthvh.com/assets/img/ansible/pix-e_1.jpg)

You can run the playbook with the following command:

    ansible-playbook -i ~/ansible/hosts playbooks/setup-camera-pix-e-gif.yml

### Pocket Pigrrl - RetroPie Image Pi 1/Zero

Complete setup playbook for the [Pocket Pigrrl](https://learn.adafruit.com/pocket-pigrrl/overview) from Adafruit.

![Pocket Pigrrls](https://garthvh.com/assets/img/ansible/pocket_pigrrl.jpg)

+ Update and Upgrade apt packages
+ Configure option values in /boot/config.txt file.
    * Audio
    * GPU Memory Split
    * Screen Settings
+ Setup [Adafruit Retrogame](https://github.com/adafruit/Adafruit-Retrogame) for GPIO buttons
    + Download and Install
    + Set retrogame permissions
    + Put the appropriate retrogame.cfg file in place
    + Set up Retrogame UDEV rule
    + Configure /etc/rc.local

You can run the playbook with the following command:

    ansible-playbook -i ~/ansible/hosts playbooks/setup-retropie-pocket-pigrrl.yml

### Wearable Time Lapse Camera - Raspbian Lite Image

Runs all of the software steps from the hard way in the [Wearable Time Lapse Camera](https://learn.adafruit.com/raspberry-pi-wearable-time-lapse-camera/overview) tutorial at Adafruit.

![Wearable Time Lapse Camera](https://garthvh.com/assets/img/ansible/wearable_timelapse_camera.jpg)

You can run the playbook with the following command:

    ansible-playbook -i ~/ansible/hosts playbooks/setup-camera-timelapse.yml