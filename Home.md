Welcome to the WM-CanOpen wiki!

## Introduction
Ce projet a pour but de mettre en place la communication CAN grâce a [CanOpen](https://github.com/CANopenNode).
Elle permettra de réduire le nombre de câble utiliser par diverse module dans [S.A.R.A](https://github.com/WalkingMachine/sara_commun/wiki/Home) et de simplifier l'interaction entre eux.

## Installation:
1. faire:

 ```
 git clone https://github.com/WalkingMachine/WM-CanOpen.git
 cd WM-CanOpen
 ```
2. Suivre le tutoriel dans [linux-CanOpen](https://github.com/WalkingMachine/WM-CanOpen/tree/master/linux-CanOpen): (Au besoin)

3. Installé can-utilis
voir: http://elinux.org/Can-utils

4. Télécharger le Kvaser SKD
voir: https://www.kvaser.com/product/kvaser-usbcan-ii-hshs/

5. Décompresser le et suivre le README pour l'instalation

## Autre lien
* [CAN_Bus](http://elinux.org/CAN_Bus)
* [linux_socketcan_can_bus_manual](http://ftp.icpdas.com/pub/cd/fieldbus_cd/can/pci/pcm_piso-can_series/driver/linux_can_driver/socketcan/linux_socketcan_can_bus_manual.pdf)
* [Sitara_AM35x_CAN_(HECC)_Linux_Driver](http://processors.wiki.ti.com/index.php/Sitara_AM35x_CAN_(HECC)_Linux_Driver)


* [CAN_bus](https://en.wikipedia.org/wiki/CAN_bus)
* [usbtin](http://www.fischl.de/usbtin/)
* http://www.fischl.de/usbtin/linux_can_socketcan/

#Instalation
* [driver_level2_sokcetcan](http://www.vscp.org/wiki/doku.php/howto/driver_level2_sokcetcan)
* [linux_can_socketcan](http://www.fischl.de/usbtin/linux_can_socketcan/)
* [How_to_configure_and_use_CAN_bus](https://developer.ridgerun.com/wiki/index.php/How_to_configure_and_use_CAN_bus)

## [Liste des taches en cours](https://github.com/WalkingMachine/WM-CanOpen/projects)

- [ ] Create more wiki pages
- [X] [[Transcrire les commande comprise par le MDC1230]]
- [X] Program the MDC1230
- [ ] Use the wiki page to see if the command is valid

## Setup Hardware
kvaser(+120ohm) --> bob15_modified(+ 120ohm) --> MDC1230

> Insert here the rest of the instruction.

> Lien dun projet utilisant un conecteur rs232/can: http://www.learningaboutelectronics.com/Articles/MCP2551-CAN-transceiver-circuit.php

## Instalation de socket-can
> en construction
> Tutoriel adapter a partir du site:http://elinux.org/Can-utils

`git clone https://github.com/linux-can/can-utils.git`
`cd can-utils`
`./autogen.sh`
Si la commande echoue faite la suivante et reesayer.
`sudo apt-get install dh-autoreconf`

`./configure`
`make`
`sudo make install`