#Table des matière
* [0x1000](https://github.com/WalkingMachine/WM-CanOpen/wiki/DriveMoteur:-MDC1230:-Mandatory-Objects#0x1000)
* [0x1001](https://github.com/WalkingMachine/WM-CanOpen/wiki/DriveMoteur:-MDC1230:-Mandatory-Objects#0x1001)
* [0x1018](https://github.com/WalkingMachine/WM-CanOpen/wiki/DriveMoteur:-MDC1230:-Mandatory-Objects#0x1018)
 * [0x1018[0]](https://github.com/WalkingMachine/WM-CanOpen/wiki/DriveMoteur:-MDC1230:-Mandatory-Objects#number-of-entries)
 * [0x1018[1]](https://github.com/WalkingMachine/WM-CanOpen/wiki/DriveMoteur:-MDC1230:-Mandatory-Objects#vendor-id)
 * [0x1018[2]](https://github.com/WalkingMachine/WM-CanOpen/wiki/DriveMoteur:-MDC1230:-Mandatory-Objects#product-code)
 * [0x1018[3]](https://github.com/WalkingMachine/WM-CanOpen/wiki/DriveMoteur:-MDC1230:-Mandatory-Objects#revision-number)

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