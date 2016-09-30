#Table des matiere
//a faire

#Courte info
//a faire

#Instalation logiciel
//a faire ici section qui detaille les etape pour.

voir: 
[roboteq site](http://roboteq.com/index.php/roboteq-products-and-services/brushed-dc-motor-controllers/mdc-fdc-medium-power/mdc1230-detail#resources)


#CanOpen
Voici la list des commandes qui peut lui etre adresser:
##MandatoryObjects
* [0x1000](https://github.com/WalkingMachine/WM-CanOpen/wiki/Object-Dictionary#0x1000)(Device type): [voir valeur info](https://github.com/WalkingMachine/WM-CanOpen/wiki/DriveMoteur:-MDC1230#0x1000)
* [0x1001](https://github.com/WalkingMachine/WM-CanOpen/wiki/Object-Dictionary#0x1001)(Error Register): [voir valeur info](https://github.com/WalkingMachine/WM-CanOpen/wiki/DriveMoteur:-MDC1230#0x1001)
* [0x1018](https://github.com/WalkingMachine/WM-CanOpen/wiki/Object-Dictionary#0x1018)(Identity Object): [voir valeur info](https://github.com/WalkingMachine/WM-CanOpen/wiki/DriveMoteur:-MDC1230#0x1018)

##Optional Objects
* [0x1008](https://github.com/WalkingMachine/WM-CanOpen/wiki/Object-Dictionary#0x1008)(Manufacturer Device Name): [voir valeur info](https://github.com/WalkingMachine/WM-CanOpen/wiki/DriveMoteur:-MDC1230#0x1008)
* [0x1009](https://github.com/WalkingMachine/WM-CanOpen/wiki/Object-Dictionary#0x1009)(Manufacturer Hardware Version): [voir valeur info](https://github.com/WalkingMachine/WM-CanOpen/wiki/DriveMoteur:-MDC1230#0x1009)
* [0x100A](https://github.com/WalkingMachine/WM-CanOpen/wiki/Object-Dictionary#0x100a)(Manufacturer Software Version): [voir valeur info](https://github.com/WalkingMachine/WM-CanOpen/wiki/DriveMoteur:-MDC1230#0x100a)
* [0x1016](https://github.com/WalkingMachine/WM-CanOpen/wiki/Object-Dictionary#0x1016)(Consumer Heartbeat Time): [voir valeur info](https://github.com/WalkingMachine/WM-CanOpen/wiki/DriveMoteur:-MDC1230#0x1016)
* [0x1017](https://github.com/WalkingMachine/WM-CanOpen/wiki/Object-Dictionary#0x1017)(Producer Heartbeat Time): [voir valeur info](https://github.com/WalkingMachine/WM-CanOpen/wiki/DriveMoteur:-MDC1230#0x1017)

---
###0x1000
######Motor Controller
|ObjectType|DataType|LowLimit|HighLimit|DefaultValue|
|----------|--------|--------|---------|------------|
|0x07|0x0007|||0x000F0191|

---
###0x1001
######Error register
|ObjectType|DataType|LowLimit|HighLimit|DefaultValue|
|----------|--------|--------|---------|------------|
|0x07|0x0005|||0|

---
###0x1008
######Manufacturer Device Name
|ObjectType|DataType|LowLimit|HighLimit|DefaultValue|
|----------|--------|--------|---------|------------|
|0x7|0x0009|||Roboteq|

---
###0x1009
######Manufacturer Hardware Version
|ObjectType|DataType|LowLimit|HighLimit|DefaultValue|
|----------|--------|--------|---------|------------|
|0x7|0x0009|||0|

---
###0x100A
######Manufacturer Software Version
|ObjectType|DataType|LowLimit|HighLimit|DefaultValue|
|----------|--------|--------|---------|------------|
|0x7|0x0009|||2|

---
###0x1016
######Consumer Heartbeat Time
|ObjectType|number of:Sub-Index|
|----------|-------------------|
|0x08|5|
######Number of entries
|Sub-Index|ObjectType|DataType|LowLimit|HighLimit|DefaultValue|
|---------|----------|--------|--------|---------|------------|
|0x00|0x7|0x0005|0x1||4|
######Consumer Heartbeat Time
|Sub-Index|ObjectType|DataType|LowLimit|HighLimit|DefaultValue|
|---------|----------|--------|--------|---------|------------|
|0x01|0x7|0x0007|||0|
######Consumer Heartbeat Time
|Sub-Index|ObjectType|DataType|LowLimit|HighLimit|DefaultValue|
|---------|----------|--------|--------|---------|------------|
|0x02|0x7|0x0007|||0|
######Consumer Heartbeat Time
|Sub-Index|ObjectType|DataType|LowLimit|HighLimit|DefaultValue|
|---------|----------|--------|--------|---------|------------|
|0x03|0x7|0x0007|||0|
######Consumer Heartbeat Time
|Sub-Index|ObjectType|DataType|LowLimit|HighLimit|DefaultValue|
|---------|----------|--------|--------|---------|------------|
|0x04|0x7|0x0007|||0|

---
###0x1017
######Producer Heartbeat Time
|ObjectType|DataType|LowLimit|HighLimit|DefaultValue|
|----------|--------|--------|---------|------------|
|0x7|0x0006|||100|

---
###0x1018
######Identity Object
|ObjectType|number of:Sub-Index|
|----------|-------------------|
|0x08|4|
######Number of entries
|Sub-Index|ObjectType|DataType|LowLimit|HighLimit|DefaultValue|
|---------|----------|--------|--------|---------|------------|
|0x00|0x7|0x0005|||3|
######Vendor ID
|Sub-Index|ObjectType|DataType|LowLimit|HighLimit|DefaultValue|
|---------|----------|--------|--------|---------|------------|
|0x01|0x7|0x0007|||0|
######Product code
|Sub-Index|ObjectType|DataType|LowLimit|HighLimit|DefaultValue|
|---------|----------|--------|--------|---------|------------|
|0x02|0x7|0x0007|||0xFFFFFFFF|
######Revision number
|Sub-Index|ObjectType|DataType|LowLimit|HighLimit|DefaultValue|
|---------|----------|--------|--------|---------|------------|
|0x03|0x7|0x0007|||0xFFFFFFFF|


