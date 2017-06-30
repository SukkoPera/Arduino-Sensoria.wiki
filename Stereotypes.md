Stereotypes describe how to interpret data that is read from a transducer or written to it.

Stereotypes are identified by a two-character code which is reported together with each transducer in the HLO/QRY command replies.

## Known Stereotypes
The following stereotypes are currently defined:

### WD - Weather Data

Data encoded with the WD stereotype contains ore or more sections of the format:

```<label>:<value>```

If more than one section is present, every section MUST be separated by a single space character. The following sections are currently defined:

| Label | Value                                           |
|-------|-------------------------------------------------|
| T     | Temperature [degrees Celsius]                   |
| H     | Relative Humidity [percentage]                  |
| LP    | Local Pressure [mbar]                           |
| SP    | Sea-Level Pressure [mbar]                       |
| A     | Altitude [meters above sea-level]               |
| LX    | Illuminance [lux]                               |
| LU    | Illuminance [0 (total dark) - 1023 (max light)] |


### RD - Relay Data

### CR - Controlled Relay Data

### MD - Motion Detection Data