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