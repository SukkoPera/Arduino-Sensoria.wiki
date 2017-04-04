### HLO
Requests node information (can also be sent to broadcast address, all nodes must reply):
* Request: `HLO`
* Reply: `HLO <node_name> (<type> <stereotype> <description>)|...`
* Example:

        <-- HLO
        --> HLO Outdoor-1 OT S WD Outdoor Temperature|OH S WD Outdoor Humidity|OP S WD Outdoor Pressure

### QRY
Request details of a specific transducer:
* Request: `QRY <name>`
* Reply: `QRY <name>|<type>|<stereotype>|<description>|<version>`
* Example:

        <-- QRY OT
        --> QRY OT|S|WD|Outdoor Temperature|20160125

### REA
Reads a transducer:
* Request: `REA <name>`
* Successful Reply: `REA OK <value>`
* Failure Reply: `REA ERR [reason]`
* Examples:

        <-- REA OH
        --> REA OK T:11.00 H:40.00

        <-- REA TT
        --> REA ERR No such transducer: TT


### WRI
Writes to an actuator (Sensors cannot be written to)
* Request: `WRI <name> <value>`
* Successful Reply: `WRI OK`
* Failure Reply: `WRI ERR [reason]`
* Examples:

        <-- WRI RH ON
        --> WRI OK

        <-- WRI RB OFF
        --> WRI ERR No such transducer: TT

### CFG (Not yet implemented)
Configures a setting on a transducer