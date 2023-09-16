The "Frequency Info" Module aims to provide an overview of all frequencies defined in the current session.

![Frequency info module]()

The Frequency info module is divided into three columns, one for ground, tower and departure frequencies respectively.

![Frequency entry]()

Every frequency entry consists of the following information:
- top left: the Frequency in digits in seven-segment font.
- top right: the definition of how to contact that frequency by text. WIP: In future, there will be the option to display the voice version instead.
- bottom: the area this frequency is responsible for. WIP: In future, there will be the option to display the readback instead.

the classification of frequencies is based on the "write" field. To be classified, this field must contain one of the following (case-insensitive):
- Ground: GROUND, APRON
- Tower: TOWER
- Departure: DEPARTURE, CENTER, RADAR

if none applies, the frequency won't be displayed and a warning will be shown when the module is loaded.