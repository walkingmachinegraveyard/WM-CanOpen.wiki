#Table des matière

---
###0x2000
######Cmd_CANGO
|ObjectType|number of:Sub-Index|
|----------|-------------------|
|0x08|3|
######Sub-Index
|ParameterName|Sub-Index|ObjectType|DataType|LowLimit|HighLimit|DefaultValue|AccessType|PDOMapping|
|-------------|---------|----------|--------|--------|---------|------------|----------|----------|
|Number of entries|0x00|0x7|0x0005|||0x02|Read-Only|0|
|Cmd_CANGO 1|0x01|0x7|0x0004||||Write-Only|1|
|Cmd_CANGO 2|0x02|0x7|0x0004||||Write-Only|1|

---
###0x2001
######Cmd_MOTPOS
|ObjectType|number of:Sub-Index|
|----------|-------------------|
|0x08|3|
######Sub-Index
|ParameterName|Sub-Index|ObjectType|DataType|LowLimit|HighLimit|DefaultValue|AccessType|PDOMapping|
|-------------|---------|----------|--------|--------|---------|------------|----------|----------|
|Number of entries|0x00|0x7|0x0005|||0x02|Read-Only|0|
|Channel_1|0x01|0x7|0x0004||||Write-Only|1|
|Channel_2|0x02|0x7|0x0004||||Write-Only|1|

---
###0x2002
######Cmd_MOTVEL
|ObjectType|number of:Sub-Index|
|----------|-------------------|
|0x08|3|
######Sub-Index
|ParameterName|Sub-Index|ObjectType|DataType|LowLimit|HighLimit|DefaultValue|AccessType|PDOMapping|
|-------------|---------|----------|--------|--------|---------|------------|----------|----------|
|Number of entries|0x00|0x7|0x0005|||0x02|Read-Only|1|
|Velocity 1|0x01|0x7|0x0004||||Write-Only|1|
|Velocity 2|0x02|0x7|0x0004||||Write-Only|1|

---
###0x2003
######Cmd_SENCNTR
|ObjectType|number of:Sub-Index|
|----------|-------------------|
|0x08|3|
######Sub-Index
|ParameterName|Sub-Index|ObjectType|DataType|LowLimit|HighLimit|DefaultValue|AccessType|PDOMapping|
|-------------|---------|----------|--------|--------|---------|------------|----------|----------|
|Number of entries|0x00|0x7|0x0005|||0x02|Read-Only|1|
|Counter 1|0x01|0x7|0x0004||||Write-Only|1|
|Counter 2|0x02|0x7|0x0004||||Write-Only|1|

---
###0x2004
######Cmd_SBLCNTR
|ObjectType|number of:Sub-Index|
|----------|-------------------|
|0x08|3|
######Sub-Index
|ParameterName|Sub-Index|ObjectType|DataType|LowLimit|HighLimit|DefaultValue|AccessType|PDOMapping|
|-------------|---------|----------|--------|--------|---------|------------|----------|----------|
|Number of entries|0x00|0x7|0x0005|||0x02|Read-Only|1|
|Counter 1|0x01|0x7|0x0004||||Write-Only|1|
|Counter 2|0x02|0x7|0x0004||||Write-Only|1|

---
###0x2005
######Cmd_VAR
|ObjectType|number of:Sub-Index|
|----------|-------------------|
|0x08|17|
######Sub-Index
|ParameterName|Sub-Index|ObjectType|DataType|LowLimit|HighLimit|DefaultValue|AccessType|PDOMapping|
|-------------|---------|----------|--------|--------|---------|------------|----------|----------|
|Number of entries|0x00|0x7|0x0005|||0x10|Read-Only|1|
|UserVar 1|0x01|0x7|0x0004||||Write-Only|1|
|UserVar 2|0x02|0x7|0x0004||||Write-Only|1|
|UserVar 3|0x03|0x7|0x0004||||Write-Only|1|
|UserVar 4|0x04|0x7|0x0004||||Write-Only|1|
|UserVar 5|0x05|0x7|0x0004||||Write-Only|1|
|UserVar 6|0x06|0x7|0x0004||||Write-Only|1|
|UserVar 7|0x07|0x7|0x0004||||Write-Only|1|
|UserVar 8|0x08|0x7|0x0004||||Write-Only|1|
|UserVar 9|0x09|0x7|0x0004||||Write-Only|1|
|UserVar 10|0x0A|0x7|0x0004||||Write-Only|1|
|UserVar 11|0x0B|0x7|0x0004||||Write-Only|1|
|UserVar 12|0x0C|0x7|0x0004||||Write-Only|1|
|UserVar 13|0x0D|0x7|0x0004||||Write-Only|1|
|UserVar 14|0x0E|0x7|0x0004||||Write-Only|1|
|UserVar 15|0x0F|0x7|0x0004||||Write-Only|1|
|UserVar 16|0x10|0x7|0x0004||||Write-Only|1|

---
###0x2006
######Cmd_ACCEL
|ObjectType|number of:Sub-Index|
|----------|-------------------|
|0x08|3|
######Sub-Index
|ParameterName|Sub-Index|ObjectType|DataType|LowLimit|HighLimit|DefaultValue|AccessType|PDOMapping|
|-------------|---------|----------|--------|--------|---------|------------|----------|----------|
|Number of entries|0x00|0x7|0x0005|||0x02|Read-Only|1|
|Channel_1|0x01|0x7|0x0004||||Write-Only|1|
|Channel_2|0x02|0x7|0x0004||||Write-Only|1|

---
###0x2007
######Cmd_DECEL
|ObjectType|number of:Sub-Index|
|----------|-------------------|
|0x08|3|
######Sub-Index
|ParameterName|Sub-Index|ObjectType|DataType|LowLimit|HighLimit|DefaultValue|AccessType|PDOMapping|
|-------------|---------|----------|--------|--------|---------|------------|----------|----------|
|Number of entries|0x00|0x7|0x0005|||0x02|Read-Only|1|
|Channel_1|0x01|0x7|0x0004||||Write-Only|1|
|Channel_2|0x02|0x7|0x0004||||Write-Only|1|

---
###0x2008
######Cmd_DOUT
|ObjectType|DataType|LowLimit|HighLimit|DefaultValue|AccessType|PDOMapping|
|----------|--------|--------|---------|------------|----------|----------|
|0x7|0x0005|||0|Write-Only|1|

---
###0x2009
######Cmd_DSET
|ObjectType|DataType|LowLimit|HighLimit|DefaultValue|AccessType|PDOMapping|
|----------|--------|--------|---------|------------|----------|----------|
|0x7|0x0005||||Write-Only|1|

---
###0x200A
######Cmd_DRES
|ObjectType|DataType|LowLimit|HighLimit|DefaultValue|AccessType|PDOMapping|
|----------|--------|--------|---------|------------|----------|----------|
|0x7|0x0005||||Write-Only|1|

---
###0x200B
######Cmd_HOME
|ObjectType|number of:Sub-Index|
|----------|-------------------|
|0x08|3|
######Sub-Index
|ParameterName|Sub-Index|ObjectType|DataType|LowLimit|HighLimit|DefaultValue|AccessType|PDOMapping|
|-------------|---------|----------|--------|--------|---------|------------|----------|----------|
|Highest Subindex|0x00|0x7|0x0005|||0x02|Read-Only|0|
|Cmd_HOME 1|0x01|0x7|0x0005||||Write-Only|1|
|Cmd_HOME 2|0x02|0x7|0x0005||||Write-Only|1|

---
###0x200C
######Cmd_ESTOP
|ObjectType|DataType|LowLimit|HighLimit|DefaultValue|AccessType|PDOMapping|
|----------|--------|--------|---------|------------|----------|----------|
|0x0|0x0005||||Write-Only|1|

---
###0x200D
######Cmd_MGO
|ObjectType|DataType|LowLimit|HighLimit|DefaultValue|AccessType|PDOMapping|
|----------|--------|--------|---------|------------|----------|----------|
|0x0|0x0005||||Write-Only|1|

---
###0x200E
######Cmd_MSTOP
|ObjectType|number of:Sub-Index|
|----------|-------------------|
|0x08|3|
######Sub-Index
|ParameterName|Sub-Index|ObjectType|DataType|LowLimit|HighLimit|DefaultValue|AccessType|PDOMapping|
|-------------|---------|----------|--------|--------|---------|------------|----------|----------|
|Highest Subindex|0x00|0x7|0x0005|||0x02|Read-Only|0|
|Cmd_MSTOP 1|0x01|0x7|0x0005||||Write-Only|1|
|Cmd_MSTOP 2|0x02|0x7|0x0005||||Write-Only|1|

---
###0x200F
######Cmd_MPOSREL
|ObjectType|number of:Sub-Index|
|----------|-------------------|
|0x08|3|
######Sub-Index
|ParameterName|Sub-Index|ObjectType|DataType|LowLimit|HighLimit|DefaultValue|AccessType|PDOMapping|
|-------------|---------|----------|--------|--------|---------|------------|----------|----------|
|Highest Subindex|0x00|0x7|0x0005|||0x02|Read-Only|0|
|Cmd_MPOSREL 1|0x01|0x7|0x0004||||Write-Only|1|
|Cmd_MPOSREL 2|0x02|0x7|0x0004||||Write-Only|1|