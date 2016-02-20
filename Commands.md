### VER
Requests the server versions (can also be sent to broadcast address, all clients must reply):
* Request: `VER`
* Reply: 

### QRY
Request a list of all transducers on a node.
* Request: `QRY`
* Reply: `QRY <name> <type> <stereotype> <description>|...`
* Example:

        <-- QRY
        --> QRY OT S WD Outdoor Temperature|OH S WD Outdoor Humidity|OP S WD Outdoor Pressure

Request details of a specific transducer:
* Request: `QRY <name>`
* Reply: `QRY <name>|<type>|<stereotype>|<description>|<version>`
* Example:

        <-- QRY OT
        --> QRY OT|S|WD|Outdoor Temperature|20160125

### REA
Reads a transducer:
* Request: `REA <name>`
* Reply: `REA <name> <value>`
* Example:

        <-- REA OH
        --> REA OH T:11.00 H:40.00


### WRI
Writes to an actuator (Sensors cannot be written to)

### CFG (Not yet implemented)
Configures a setting on a transducer