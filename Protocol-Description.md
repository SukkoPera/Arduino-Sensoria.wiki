Sensoria is a simple protocol based on the exchange of single lines of text between a client and a server.

The general usage pattern consists in a client sending a server a single-line text message containing a command. The server evaluates the command and replies with a single-line text reply.

Commands consist of 3-letter words. Commands MUST be in upper case, but clients SHOULD be able to interpret commands in a case-insensitive manner.

All lines MUST be terminated with a single `CR` character.

## General command format
* Command:

        <command> [args]

* Invalid command reply:

        ERR [reason]

  This reply MUST be sent when the server does not understand the command at all, for instance when an unsupported command is sent. If `reason` is not specified, it is assumed to be *Unsupported command*.

* Successful command reply:

        <command> OK [args]

  This reply MUST be sent when the server has evaluated a command correctly.

* Failed command reply:

        <command> ERR [reason]

  This reply MUST be sent when the server has correctly recognized a command but it has encountered an error during the evaluation of the command, which overall failed. A detailed failure reason can be provided in the reply (e.g.: *Invalid parameters*, *Sensor error*, etc...).

## Supported commands
### Client -> Server
#### HLO
Request node information, i.e.: name and transducer list. This command can also be sent to the broadcast address, all servers must reply in this case.
* Request: `HLO`
* Reply: `HLO <node_name> <protocol_version> (<name> <type> <stereotype> [description])|...`
* Example:

        <-- HLO
        --> HLO Outdoor-1 1 OT S WD|OH S WD|OP S WD

`protocol_version` is a number optionally followed by capital letters stating the protocol version and options the node is speaking. The only defined protocol version is 1, at the moment. No options are defined yet.

A list of transducers follows the protocol version. For every transducer, its name, type and stereotype are reported, following by an optional description. `name` is an alphanumeric string composed of two characters, case-insensitive. `type` is either `S` for sensors or `A` for actuators. `stereotype` follows the same rules as `name`. `description` is optional and can contain spaces. None of these fields can contain the pipe character `|`, which is used to separate data for different transducers.

#### QRY 
Request details of a specific transducer.
* Request: `QRY <transducer_name>`
* Reply: `QRY <name>|<type>|<stereotype>|<description>|<version>`
* Example:

        <-- QRY OT
        --> QRY OT|S|WD|Outdoor Temperature|20160125

This command is **deprecated** and will not be supported in future releases. See `HLO` for a description of fields. `version` is the transducer version, which will be no longer supported in the future.

#### REA
Read a transducer.
* Request: `REA <transducer_name>`
* Reply: `REA (OK <data>|ERR [reason])`
* Examples:

        <-- REA OH
        --> REA OK T:11.00 H:40.00

        <-- REA TT
        --> REA ERR No such transducer: TT

Data reported in the reply MUST be formatted according to the [[stereotype|Stereotypes]] the transducer conforms to, which is reported in the reply to the `HLO`/`QRY` commands.

#### WRI
Write to an actuator. Sensors cannot be written to.
* Request: `WRI <actuator_name> <data>`
* Reply: `WRI (OK|ERR [reason])`
* Examples:

        <-- WRI RH ON
        --> WRI OK

        <-- WRI RB OFF
        --> WRI ERR No such actuator: RB

Data provided in the reply MUST be formatted according to the [[stereotype|Stereotypes]] the actuator conforms to, which is reported in the reply to the `HLO`/`QRY` commands.

#### CFG
Configure a setting on a transducer.

**Not yet implemented**

#### NRQ
Issue a Notification Request.
* Request: `NRQ <transducer_name> <notification_type> [args]`

  `notification_type` can either be `PRD` for periodic notifications or `CHA` in order to be notified when the specified transducer changes value. In the former case, `args` MUST be an integer, representing the desired interval in seconds between notifications.
* Examples:

        <-- NRQ OT CHA
        --> NRQ OK

        <-- NRQ OT PRD 60
        --> NRQ OK

#### NDL
Delete a Notification Request.
* Request: `NDL <transducer_name> <notification_type>`
* Examples:

        <-- NDL OT CHA
        --> NDL OK

#### NCL
Clear all notification requests.
* Request: `NCL`
* Examples:

        <-- NCL
        --> NCL OK

### Server -> Client
#### NOT
Notification.
#### HLO
Server advertisement.

**Not yet implemented**