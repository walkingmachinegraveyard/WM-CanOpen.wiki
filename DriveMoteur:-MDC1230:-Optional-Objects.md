#Table des matière
* [0x1008](https://github.com/WalkingMachine/WM-CanOpen/wiki/DriveMoteur:-MDC1230:-Optional-Objects#0x1008)
* [0x1009](https://github.com/WalkingMachine/WM-CanOpen/wiki/DriveMoteur:-MDC1230:-Optional-Objects#0x1009)
* [0x100A](https://github.com/WalkingMachine/WM-CanOpen/wiki/DriveMoteur:-MDC1230:-Optional-Objects#0x100a)
* [0x1016](https://github.com/WalkingMachine/WM-CanOpen/wiki/DriveMoteur:-MDC1230:-Optional-Objects#0x1016)
* [0x1017](https://github.com/WalkingMachine/WM-CanOpen/wiki/DriveMoteur:-MDC1230:-Optional-Objects#0x1017)
* [0x1400](https://github.com/WalkingMachine/WM-CanOpen/wiki/DriveMoteur:-MDC1230:-Optional-Objects#0x1400)
* [0x1401](https://github.com/WalkingMachine/WM-CanOpen/wiki/DriveMoteur:-MDC1230:-Optional-Objects#0x1401)
* [0x1402](https://github.com/WalkingMachine/WM-CanOpen/wiki/DriveMoteur:-MDC1230:-Optional-Objects#0x1402)
* [0x1403](https://github.com/WalkingMachine/WM-CanOpen/wiki/DriveMoteur:-MDC1230:-Optional-Objects#0x1403)
* [0x1600](https://github.com/WalkingMachine/WM-CanOpen/wiki/DriveMoteur:-MDC1230:-Optional-Objects#0x1600)
* [0x1601](https://github.com/WalkingMachine/WM-CanOpen/wiki/DriveMoteur:-MDC1230:-Optional-Objects#0x1601)
* [0x1602](https://github.com/WalkingMachine/WM-CanOpen/wiki/DriveMoteur:-MDC1230:-Optional-Objects#0x1602)
* [0x1603](https://github.com/WalkingMachine/WM-CanOpen/wiki/DriveMoteur:-MDC1230:-Optional-Objects#0x1603)
* [0x1800](https://github.com/WalkingMachine/WM-CanOpen/wiki/DriveMoteur:-MDC1230:-Optional-Objects#0x1800)
* [0x1801](https://github.com/WalkingMachine/WM-CanOpen/wiki/DriveMoteur:-MDC1230:-Optional-Objects#0x1801)
* [0x1802](https://github.com/WalkingMachine/WM-CanOpen/wiki/DriveMoteur:-MDC1230:-Optional-Objects#0x1802)
* [0x1803](https://github.com/WalkingMachine/WM-CanOpen/wiki/DriveMoteur:-MDC1230:-Optional-Objects#0x1803)
* [0x1A00](https://github.com/WalkingMachine/WM-CanOpen/wiki/DriveMoteur:-MDC1230:-Optional-Objects#0x1A00)
* [0x1A01](https://github.com/WalkingMachine/WM-CanOpen/wiki/DriveMoteur:-MDC1230:-Optional-Objects#0x1A01)
* [0x1A02](https://github.com/WalkingMachine/WM-CanOpen/wiki/DriveMoteur:-MDC1230:-Optional-Objects#0x1A02)
* [0x1A03](https://github.com/WalkingMachine/WM-CanOpen/wiki/DriveMoteur:-MDC1230:-Optional-Objects#0x1A03)
* [0x6400](https://github.com/WalkingMachine/WM-CanOpen/wiki/DriveMoteur:-MDC1230:-Optional-Objects#0x6400)
* [0x6401](https://github.com/WalkingMachine/WM-CanOpen/wiki/DriveMoteur:-MDC1230:-Optional-Objects#0x6401)
* [0x6402](https://github.com/WalkingMachine/WM-CanOpen/wiki/DriveMoteur:-MDC1230:-Optional-Objects#0x6402)
* [0x6403](https://github.com/WalkingMachine/WM-CanOpen/wiki/DriveMoteur:-MDC1230:-Optional-Objects#0x6403)
* [0x6404](https://github.com/WalkingMachine/WM-CanOpen/wiki/DriveMoteur:-MDC1230:-Optional-Objects#0x6404)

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
###0x1400
######1st Receive PDO Communication Parameter
|ObjectType|number of:Sub-Index|
|----------|-------------------|
|0x09|3|
######Number of entries
|Sub-Index|ObjectType|DataType|LowLimit|HighLimit|DefaultValue|
|---------|----------|--------|--------|---------|------------|
|0x00|0x7|0x0005|0x02|0x05|2|
######COB-ID
|Sub-Index|ObjectType|DataType|LowLimit|HighLimit|DefaultValue|
|---------|----------|--------|--------|---------|------------|
|0x01|0x7|0x0007|0x00000001|0xFFFFFFFF|$NODEID+0x200|
######Transmission Type
|Sub-Index|ObjectType|DataType|LowLimit|HighLimit|DefaultValue|
|---------|----------|--------|--------|---------|------------|
|0x02|0x7|0x0005|||255|

---
###0x1401
######2nd Receive PDO Communication Parameter
|ObjectType|number of:Sub-Index|
|----------|-------------------|
|0x09|3|
######Number of entries
|Sub-Index|ObjectType|DataType|LowLimit|HighLimit|DefaultValue|
|---------|----------|--------|--------|---------|------------|
|0x00|0x7|0x0005|0x02|0x05|2|
######COB-ID
|Sub-Index|ObjectType|DataType|LowLimit|HighLimit|DefaultValue|
|---------|----------|--------|--------|---------|------------|
|0x01|0x7|0x0007|0x00000001|0xFFFFFFFF|$NODEID+0x300|
######Transmission Type
|Sub-Index|ObjectType|DataType|LowLimit|HighLimit|DefaultValue|
|---------|----------|--------|--------|---------|------------|
|0x02|0x7|0x0005|||255|

---
###0x1402
######3rd Receive PDO Communication Parameter
|ObjectType|number of:Sub-Index|
|----------|-------------------|
|0x09|3|
######Number of entries
|Sub-Index|ObjectType|DataType|LowLimit|HighLimit|DefaultValue|
|---------|----------|--------|--------|---------|------------|
|0x00|0x7|0x0005|0x02|0x05|2|
######COB-ID
|Sub-Index|ObjectType|DataType|LowLimit|HighLimit|DefaultValue|
|---------|----------|--------|--------|---------|------------|
|0x01|0x7|0x0007|0x00000001|0xFFFFFFFF|$NODEID+0x400|
######Transmission Type
|Sub-Index|ObjectType|DataType|LowLimit|HighLimit|DefaultValue|
|---------|----------|--------|--------|---------|------------|
|0x02|0x7|0x0005|||255|

---
###0x1403
######4st Receive PDO Communication Parameter
|ObjectType|number of:Sub-Index|
|----------|-------------------|
|0x09|3|
######Number of entries
|Sub-Index|ObjectType|DataType|LowLimit|HighLimit|DefaultValue|
|---------|----------|--------|--------|---------|------------|
|0x00|0x7|0x0005|0x02|0x05|2|
######COB-ID
|Sub-Index|ObjectType|DataType|LowLimit|HighLimit|DefaultValue|
|---------|----------|--------|--------|---------|------------|
|0x01|0x7|0x0007|0x00000001|0xFFFFFFFF|$NODEID+0x500|
######Transmission Type
|Sub-Index|ObjectType|DataType|LowLimit|HighLimit|DefaultValue|
|---------|----------|--------|--------|---------|------------|
|0x02|0x7|0x0005|||255|

---
###0x1600
######1st Receive PDO Mapping Parameter
|ObjectType|number of:Sub-Index|
|----------|-------------------|
|0x08|3|
######Number of entries
|Sub-Index|ObjectType|DataType|LowLimit|HighLimit|DefaultValue|
|---------|----------|--------|--------|---------|------------|
|0x00|0x7|0x0005|||2|
######PDO Mapping Entry - Cmd_VAR 1
|Sub-Index|ObjectType|DataType|LowLimit|HighLimit|DefaultValue|
|---------|----------|--------|--------|---------|------------|
|0x01|0x7|0x0007|||0x20050120|
######PDO Mapping Entry - Cmd_VAR 2
|Sub-Index|ObjectType|DataType|LowLimit|HighLimit|DefaultValue|
|---------|----------|--------|--------|---------|------------|
|0x02|0x7|0x0007|||0x20050220|

---
###0x1601
######2nd Receive PDO Mapping Parameter
|ObjectType|number of:Sub-Index|
|----------|-------------------|
|0x08|3|
######Number of entries
|Sub-Index|ObjectType|DataType|LowLimit|HighLimit|DefaultValue|
|---------|----------|--------|--------|---------|------------|
|0x00|0x7|0x0005|||2|
######PDO Mapping Entry - Cmd_VAR 3
|Sub-Index|ObjectType|DataType|LowLimit|HighLimit|DefaultValue|
|---------|----------|--------|--------|---------|------------|
|0x01|0x7|0x0007|||0x20050320|
######PDO Mapping Entry - Cmd_VAR 4
|Sub-Index|ObjectType|DataType|LowLimit|HighLimit|DefaultValue|
|---------|----------|--------|--------|---------|------------|
|0x02|0x7|0x0007|||0x20050420|

---
###0x1602
######3nd Receive PDO Mapping Parameter
|ObjectType|number of:Sub-Index|
|----------|-------------------|
|0x08|3|
######Number of entries
|Sub-Index|ObjectType|DataType|LowLimit|HighLimit|DefaultValue|
|---------|----------|--------|--------|---------|------------|
|0x00|0x7|0x0005|||2|
######PDO Mapping Entry - Cmd_VAR 5
|Sub-Index|ObjectType|DataType|LowLimit|HighLimit|DefaultValue|
|---------|----------|--------|--------|---------|------------|
|0x01|0x7|0x0007|||0x20050520|
######PDO Mapping Entry - Cmd_VAR 6
|Sub-Index|ObjectType|DataType|LowLimit|HighLimit|DefaultValue|
|---------|----------|--------|--------|---------|------------|
|0x02|0x7|0x0007|||0x20050620|

---
###0x1603
######4nd Receive PDO Mapping Parameter
|ObjectType|number of:Sub-Index|
|----------|-------------------|
|0x08|3|
######Number of entries
|Sub-Index|ObjectType|DataType|LowLimit|HighLimit|DefaultValue|
|---------|----------|--------|--------|---------|------------|
|0x00|0x7|0x0005|||2|
######PDO Mapping Entry - Cmd_VAR 7
|Sub-Index|ObjectType|DataType|LowLimit|HighLimit|DefaultValue|
|---------|----------|--------|--------|---------|------------|
|0x01|0x7|0x0007|||0x20050720|
######PDO Mapping Entry - Cmd_VAR 8
|Sub-Index|ObjectType|DataType|LowLimit|HighLimit|DefaultValue|
|---------|----------|--------|--------|---------|------------|
|0x02|0x7|0x0007|||0x20050820|

---
###0x1800
######1st Transmit PDO Communication Parameter
|ObjectType|number of:Sub-Index|
|----------|-------------------|
|0x09|5|
######Number of entries
|Sub-Index|ObjectType|DataType|LowLimit|HighLimit|DefaultValue|
|---------|----------|--------|--------|---------|------------|
|0x00|0x7|0x0005|0x02|0x05|2|
######COB-ID
|Sub-Index|ObjectType|DataType|LowLimit|HighLimit|DefaultValue|
|---------|----------|--------|--------|---------|------------|
|0x01|0x7|0x0007|0x00000001|0xFFFFFFFF|$NODEID+0x180|
######Transmission Type
|Sub-Index|ObjectType|DataType|LowLimit|HighLimit|DefaultValue|
|---------|----------|--------|--------|---------|------------|
|0x02|0x7|0x0005|||255|
######Inhibit Time
|Sub-Index|ObjectType|DataType|LowLimit|HighLimit|DefaultValue|
|---------|----------|--------|--------|---------|------------|
|0x03|0x7|0x0006|||10|
######Event Timer
|Sub-Index|ObjectType|DataType|LowLimit|HighLimit|DefaultValue|
|---------|----------|--------|--------|---------|------------|
|0x04|0x7|0x0006|||0|

---
###0x1801
######2nd Transmit PDO Communication Parameter
|ObjectType|number of:Sub-Index|
|----------|-------------------|
|0x09|5|
######Number of entries
|Sub-Index|ObjectType|DataType|LowLimit|HighLimit|DefaultValue|
|---------|----------|--------|--------|---------|------------|
|0x00|0x7|0x0005|0x02|0x05|5|
######COB-ID
|Sub-Index|ObjectType|DataType|LowLimit|HighLimit|DefaultValue|
|---------|----------|--------|--------|---------|------------|
|0x01|0x7|0x0007|0x00000001|0xFFFFFFFF|$NODEID+0x280|
######Transmission Type
|Sub-Index|ObjectType|DataType|LowLimit|HighLimit|DefaultValue|
|---------|----------|--------|--------|---------|------------|
|0x02|0x7|0x0005|||255|
######Inhibit Time
|Sub-Index|ObjectType|DataType|LowLimit|HighLimit|DefaultValue|
|---------|----------|--------|--------|---------|------------|
|0x03|0x7|0x0006|||10|
######Event Timer
|Sub-Index|ObjectType|DataType|LowLimit|HighLimit|DefaultValue|
|---------|----------|--------|--------|---------|------------|
|0x04|0x7|0x0006|||0|

---
###0x1802
######3nd Transmit PDO Communication Parameter
|ObjectType|number of:Sub-Index|
|----------|-------------------|
|0x09|5|
######Number of entries
|Sub-Index|ObjectType|DataType|LowLimit|HighLimit|DefaultValue|
|---------|----------|--------|--------|---------|------------|
|0x00|0x7|0x0005|0x02|0x05|5|
######COB-ID
|Sub-Index|ObjectType|DataType|LowLimit|HighLimit|DefaultValue|
|---------|----------|--------|--------|---------|------------|
|0x01|0x7|0x0007|0x00000001|0xFFFFFFFF|$NODEID+0x380|
######Transmission Type
|Sub-Index|ObjectType|DataType|LowLimit|HighLimit|DefaultValue|
|---------|----------|--------|--------|---------|------------|
|0x02|0x7|0x0005|||255|
######Inhibit Time
|Sub-Index|ObjectType|DataType|LowLimit|HighLimit|DefaultValue|
|---------|----------|--------|--------|---------|------------|
|0x03|0x7|0x0006|||10|
######Event Timer
|Sub-Index|ObjectType|DataType|LowLimit|HighLimit|DefaultValue|
|---------|----------|--------|--------|---------|------------|
|0x04|0x7|0x0006|||0|

---
###0x1803
######4nd Transmit PDO Communication Parameter
|ObjectType|number of:Sub-Index|
|----------|-------------------|
|0x09|5|
######Number of entries
|Sub-Index|ObjectType|DataType|LowLimit|HighLimit|DefaultValue|
|---------|----------|--------|--------|---------|------------|
|0x00|0x7|0x0005|0x02|0x05|5|
######COB-ID
|Sub-Index|ObjectType|DataType|LowLimit|HighLimit|DefaultValue|
|---------|----------|--------|--------|---------|------------|
|0x01|0x7|0x0007|0x00000001|0xFFFFFFFF|$NODEID+0x480|
######Transmission Type
|Sub-Index|ObjectType|DataType|LowLimit|HighLimit|DefaultValue|
|---------|----------|--------|--------|---------|------------|
|0x02|0x7|0x0005|||255|
######Inhibit Time
|Sub-Index|ObjectType|DataType|LowLimit|HighLimit|DefaultValue|
|---------|----------|--------|--------|---------|------------|
|0x03|0x7|0x0006|||10|
######Event Timer
|Sub-Index|ObjectType|DataType|LowLimit|HighLimit|DefaultValue|
|---------|----------|--------|--------|---------|------------|
|0x04|0x7|0x0006|||0|

---
###0x1A00
######1st Transmit PDO Mapping Parameter
|ObjectType|number of:Sub-Index|
|----------|-------------------|
|0x08|3|
######Number of entries
|Sub-Index|ObjectType|DataType|LowLimit|HighLimit|DefaultValue|
|---------|----------|--------|--------|---------|------------|
|0x00|0x7|0x0005|||2|
######PDO Mapping Entry - Qry_VAR 9
|Sub-Index|ObjectType|DataType|LowLimit|HighLimit|DefaultValue|
|---------|----------|--------|--------|---------|------------|
|0x01|0x7|0x0007|||0x21060920|
######PDO Mapping Entry - Qry_VAR 10
|Sub-Index|ObjectType|DataType|LowLimit|HighLimit|DefaultValue|
|---------|----------|--------|--------|---------|------------|
|0x02|0x7|0x0007|||0x21060A20|

---
###0x1A01
######2st Transmit PDO Mapping Parameter
|ObjectType|number of:Sub-Index|
|----------|-------------------|
|0x08|3|
######Number of entries
|Sub-Index|ObjectType|DataType|LowLimit|HighLimit|DefaultValue|
|---------|----------|--------|--------|---------|------------|
|0x00|0x7|0x0005|||2|
######PDO Mapping Entry - Qry_VAR 11
|Sub-Index|ObjectType|DataType|LowLimit|HighLimit|DefaultValue|
|---------|----------|--------|--------|---------|------------|
|0x01|0x7|0x0007|||0x21060B20|
######PDO Mapping Entry - Qry_VAR 12
|Sub-Index|ObjectType|DataType|LowLimit|HighLimit|DefaultValue|
|---------|----------|--------|--------|---------|------------|
|0x02|0x7|0x0007|||0x21060C20|

---
###0x1A02
######3st Transmit PDO Mapping Parameter
|ObjectType|number of:Sub-Index|
|----------|-------------------|
|0x08|3|
######Number of entries
|Sub-Index|ObjectType|DataType|LowLimit|HighLimit|DefaultValue|
|---------|----------|--------|--------|---------|------------|
|0x00|0x7|0x0005|||2|
######PDO Mapping Entry - Qry_VAR 13
|Sub-Index|ObjectType|DataType|LowLimit|HighLimit|DefaultValue|
|---------|----------|--------|--------|---------|------------|
|0x01|0x7|0x0007|||0x21060D20|
######PDO Mapping Entry - Qry_VAR 14
|Sub-Index|ObjectType|DataType|LowLimit|HighLimit|DefaultValue|
|---------|----------|--------|--------|---------|------------|
|0x02|0x7|0x0007|||0x21060E20|

---
###0x1A03
######4st Transmit PDO Mapping Parameter
|ObjectType|number of:Sub-Index|
|----------|-------------------|
|0x08|3|
######Number of entries
|Sub-Index|ObjectType|DataType|LowLimit|HighLimit|DefaultValue|
|---------|----------|--------|--------|---------|------------|
|0x00|0x7|0x0005|||2|
######PDO Mapping Entry - Qry_VAR 15
|Sub-Index|ObjectType|DataType|LowLimit|HighLimit|DefaultValue|
|---------|----------|--------|--------|---------|------------|
|0x01|0x7|0x0007|||0x21060F20|
######PDO Mapping Entry - Qry_VAR 16
|Sub-Index|ObjectType|DataType|LowLimit|HighLimit|DefaultValue|
|---------|----------|--------|--------|---------|------------|
|0x02|0x7|0x0007|||0x21061020|

---
###0x6400
######Digital Input
|ObjectType|number of:Sub-Index|
|----------|-------------------|
|0x08|16|
######Number of entries
|Sub-Index|ObjectType|DataType|LowLimit|HighLimit|DefaultValue|
|---------|----------|--------|--------|---------|------------|
|0x00|0x7|0x0005|||15|
######Digital Input 1
|Sub-Index|ObjectType|DataType|LowLimit|HighLimit|DefaultValue|
|---------|----------|--------|--------|---------|------------|
|0x01|0x7|0x0001||||
######Digital Input 2
|Sub-Index|ObjectType|DataType|LowLimit|HighLimit|DefaultValue|
|---------|----------|--------|--------|---------|------------|
|0x02|0x7|0x0001||||
######Digital Input 3
|Sub-Index|ObjectType|DataType|LowLimit|HighLimit|DefaultValue|
|---------|----------|--------|--------|---------|------------|
|0x03|0x7|0x0001||||
######Digital Input 4
|Sub-Index|ObjectType|DataType|LowLimit|HighLimit|DefaultValue|
|---------|----------|--------|--------|---------|------------|
|0x04|0x7|0x0001||||
######Digital Input 5
|Sub-Index|ObjectType|DataType|LowLimit|HighLimit|DefaultValue|
|---------|----------|--------|--------|---------|------------|
|0x05|0x7|0x0001||||
######Digital Input 6
|Sub-Index|ObjectType|DataType|LowLimit|HighLimit|DefaultValue|
|---------|----------|--------|--------|---------|------------|
|0x06|0x7|0x0001||||
######Digital Input 7
|Sub-Index|ObjectType|DataType|LowLimit|HighLimit|DefaultValue|
|---------|----------|--------|--------|---------|------------|
|0x07|0x7|0x0001||||
######Digital Input 8
|Sub-Index|ObjectType|DataType|LowLimit|HighLimit|DefaultValue|
|---------|----------|--------|--------|---------|------------|
|0x08|0x7|0x0001||||
######Digital Input 9
|Sub-Index|ObjectType|DataType|LowLimit|HighLimit|DefaultValue|
|---------|----------|--------|--------|---------|------------|
|0x09|0x7|0x0001||||
######Digital Input 10
|Sub-Index|ObjectType|DataType|LowLimit|HighLimit|DefaultValue|
|---------|----------|--------|--------|---------|------------|
|0x0A|0x7|0x0001||||
######Digital Input 11
|Sub-Index|ObjectType|DataType|LowLimit|HighLimit|DefaultValue|
|---------|----------|--------|--------|---------|------------|
|0x0B|0x7|0x0001||||
######Digital Input 12
|Sub-Index|ObjectType|DataType|LowLimit|HighLimit|DefaultValue|
|---------|----------|--------|--------|---------|------------|
|0x0C|0x7|0x0001||||
######Digital Input 13
|Sub-Index|ObjectType|DataType|LowLimit|HighLimit|DefaultValue|
|---------|----------|--------|--------|---------|------------|
|0x0D|0x7|0x0001||||
######Digital Input 14
|Sub-Index|ObjectType|DataType|LowLimit|HighLimit|DefaultValue|
|---------|----------|--------|--------|---------|------------|
|0x0E|0x7|0x0001||||
######Digital Input 15
|Sub-Index|ObjectType|DataType|LowLimit|HighLimit|DefaultValue|
|---------|----------|--------|--------|---------|------------|
|0x0F|0x7|0x0001||||

---
###0x6401
######Qry_ANAIN
|ObjectType|number of:Sub-Index|
|----------|-------------------|
|0x08|9|
######Number of entries
|Sub-Index|ObjectType|DataType|LowLimit|HighLimit|DefaultValue|
|---------|----------|--------|--------|---------|------------|
|0x00|0x7|0x0005|||8|
######Analog Input 1
|Sub-Index|ObjectType|DataType|LowLimit|HighLimit|DefaultValue|
|---------|----------|--------|--------|---------|------------|
|0x01|0x7|0x0003||||
######Analog Input 2
|Sub-Index|ObjectType|DataType|LowLimit|HighLimit|DefaultValue|
|---------|----------|--------|--------|---------|------------|
|0x02|0x7|0x0003||||
######Analog Input 3
|Sub-Index|ObjectType|DataType|LowLimit|HighLimit|DefaultValue|
|---------|----------|--------|--------|---------|------------|
|0x03|0x7|0x0003||||
######Analog Input 4
|Sub-Index|ObjectType|DataType|LowLimit|HighLimit|DefaultValue|
|---------|----------|--------|--------|---------|------------|
|0x04|0x7|0x0003||||
######Analog Input 5
|Sub-Index|ObjectType|DataType|LowLimit|HighLimit|DefaultValue|
|---------|----------|--------|--------|---------|------------|
|0x05|0x7|0x0003||||
######Analog Input 6
|Sub-Index|ObjectType|DataType|LowLimit|HighLimit|DefaultValue|
|---------|----------|--------|--------|---------|------------|
|0x06|0x7|0x0003||||
######Analog Input 7
|Sub-Index|ObjectType|DataType|LowLimit|HighLimit|DefaultValue|
|---------|----------|--------|--------|---------|------------|
|0x07|0x7|0x0003||||
######Analog Input 8
|Sub-Index|ObjectType|DataType|LowLimit|HighLimit|DefaultValue|
|---------|----------|--------|--------|---------|------------|
|0x08|0x7|0x0003||||

---
###0x6402
######Qry_ANAINC
|ObjectType|number of:Sub-Index|
|----------|-------------------|
|0x08|9|
######Number of entries
|Sub-Index|ObjectType|DataType|LowLimit|HighLimit|DefaultValue|
|---------|----------|--------|--------|---------|------------|
|0x00|0x7|0x0005|||8|
######Analog Input 1
|Sub-Index|ObjectType|DataType|LowLimit|HighLimit|DefaultValue|
|---------|----------|--------|--------|---------|------------|
|0x01|0x7|0x0003||||
######Analog Input 2
|Sub-Index|ObjectType|DataType|LowLimit|HighLimit|DefaultValue|
|---------|----------|--------|--------|---------|------------|
|0x02|0x7|0x0003||||
######Analog Input 3
|Sub-Index|ObjectType|DataType|LowLimit|HighLimit|DefaultValue|
|---------|----------|--------|--------|---------|------------|
|0x03|0x7|0x0003||||
######Analog Input 4
|Sub-Index|ObjectType|DataType|LowLimit|HighLimit|DefaultValue|
|---------|----------|--------|--------|---------|------------|
|0x04|0x7|0x0003||||
######Analog Input 5
|Sub-Index|ObjectType|DataType|LowLimit|HighLimit|DefaultValue|
|---------|----------|--------|--------|---------|------------|
|0x05|0x7|0x0003||||
######Analog Input 6
|Sub-Index|ObjectType|DataType|LowLimit|HighLimit|DefaultValue|
|---------|----------|--------|--------|---------|------------|
|0x06|0x7|0x0003||||
######Analog Input 7
|Sub-Index|ObjectType|DataType|LowLimit|HighLimit|DefaultValue|
|---------|----------|--------|--------|---------|------------|
|0x07|0x7|0x0003||||
######Analog Input 8
|Sub-Index|ObjectType|DataType|LowLimit|HighLimit|DefaultValue|
|---------|----------|--------|--------|---------|------------|
|0x08|0x7|0x0003||||

---
###0x6403
######Qry_PLSIN
|ObjectType|number of:Sub-Index|
|----------|-------------------|
|0x08|7|
######Number of entries
|Sub-Index|ObjectType|DataType|LowLimit|HighLimit|DefaultValue|
|---------|----------|--------|--------|---------|------------|
|0x00|0x7|0x0005|||6|
######Pulse Input 1
|Sub-Index|ObjectType|DataType|LowLimit|HighLimit|DefaultValue|
|---------|----------|--------|--------|---------|------------|
|0x01|0x7|0x0006||||
######Pulse Input 2
|Sub-Index|ObjectType|DataType|LowLimit|HighLimit|DefaultValue|
|---------|----------|--------|--------|---------|------------|
|0x02|0x7|0x0006||||
######Pulse Input 3
|Sub-Index|ObjectType|DataType|LowLimit|HighLimit|DefaultValue|
|---------|----------|--------|--------|---------|------------|
|0x03|0x7|0x0006||||
######Pulse Input 4
|Sub-Index|ObjectType|DataType|LowLimit|HighLimit|DefaultValue|
|---------|----------|--------|--------|---------|------------|
|0x04|0x7|0x0006||||
######Pulse Input 5
|Sub-Index|ObjectType|DataType|LowLimit|HighLimit|DefaultValue|
|---------|----------|--------|--------|---------|------------|
|0x05|0x7|0x0006||||
######Pulse Input 6
|Sub-Index|ObjectType|DataType|LowLimit|HighLimit|DefaultValue|
|---------|----------|--------|--------|---------|------------|
|0x06|0x7|0x0006||||

---
###0x6404
######Qry_PLSINC
|ObjectType|number of:Sub-Index|
|----------|-------------------|
|0x08|7|
######Number of entries
|Sub-Index|ObjectType|DataType|LowLimit|HighLimit|DefaultValue|
|---------|----------|--------|--------|---------|------------|
|0x00|0x7|0x0005|||6|
######Pulse Input 1
|Sub-Index|ObjectType|DataType|LowLimit|HighLimit|DefaultValue|
|---------|----------|--------|--------|---------|------------|
|0x01|0x7|0x0003||||
######Pulse Input 2
|Sub-Index|ObjectType|DataType|LowLimit|HighLimit|DefaultValue|
|---------|----------|--------|--------|---------|------------|
|0x02|0x7|0x0003||||
######Pulse Input 3
|Sub-Index|ObjectType|DataType|LowLimit|HighLimit|DefaultValue|
|---------|----------|--------|--------|---------|------------|
|0x03|0x7|0x0003||||
######Pulse Input 4
|Sub-Index|ObjectType|DataType|LowLimit|HighLimit|DefaultValue|
|---------|----------|--------|--------|---------|------------|
|0x04|0x7|0x0003||||
######Pulse Input 5
|Sub-Index|ObjectType|DataType|LowLimit|HighLimit|DefaultValue|
|---------|----------|--------|--------|---------|------------|
|0x05|0x7|0x0003||||
######Pulse Input 6
|Sub-Index|ObjectType|DataType|LowLimit|HighLimit|DefaultValue|
|---------|----------|--------|--------|---------|------------|
|0x06|0x7|0x0003||||