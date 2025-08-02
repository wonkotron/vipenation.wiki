# VIPENATION
A collection of resources for [Falcon BMS](https://www.falcon-bms.com)

# Theater Modification Build System
Provides a framework creating, updating, and packaging modifications to __existing__ theaters.  The goal of any developer using this toolchain is to create the least intrusive modifications possible so that upstream changes can be easily merged.

## Toolchain
### Dependencies
* Python 3.x

### [build_theater.py](../blob/main/build_theater.py)
A command line utility for packaging theater modifications.  [Usage Example](../blob/main/theaters/build_ag_ito.bat)

### [build_theater_configuration.py](../blob/main/build_theater_configuration.py)
Defines an expected data structure in JSON format that is consumed by the `build_theater.py --config` command line option.  [JSON Example](../blob/main/theaters/build_ag_ito.json)
