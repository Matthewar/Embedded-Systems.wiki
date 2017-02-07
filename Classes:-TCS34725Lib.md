This page documents the methods and variables of the class _TCS34725Lib_. **NOT YET RELEASED**

This class is for interfacing by I2C with the RGB sensor TCS34725.

# Methods
## Public:
| Method | Arguments | Return | Details |
| ------ | --------- | ------ | ------- |

## Private:
| Method | Arguments | Return | Details |
| --- | --- | --- | --- |
| \_\_init\_\_(i2c): | _i2c_: (I2C object) from parent | None | Constructor: Loads I2C and internal data |
| \_\_WriteData(reg,data,length): | _reg_: (Int) Register to write to<br />_data_: (Int) Data to send<br />_length_: (Int) Length of data in bytes | None | Writes one or two bytes to the chip |
| \_\_ReadData(reg,length): | _reg_: (Int) Register to read from<br />_length_: (Int) Number of bytes to read | (Int) Byte(s) read from chip |

# Constants
## Public
| Name | Details |
| ---- | ------- |
| INTERNAL_REGISTER | Dictionary of internal registers and their corresponding addresses<br />Keys: "ENABLE", "ATIME", "WTIME", "AILTL", "AILTH", "AIHTL", "AIHTH", "PERS", "CONFIG", "CONTROL", "ID", "STATUS", CDATAL", "CDATAH", "RDATAL", "RDATAH", "GDATAL", "GDATAH", "BDATAL", BDATAH" |
| RGBC_INTEG_CYCLES | Dictionary of integration cycle values and corresponding field values<br />Keys: 1, 10, 42, 64, 256 |
| WAIT_TIMES | Dictionary of wait times and corresponding field values<br />Keys: 1, 85, 256 |
| PERS_VALUES | Dictionary of persistence values and corresponding field values<br />Keys: 0 - every RGBC cycle generates an interrupt; 1 to 5, 10, 15, 20, ..., 60 - number of clear channel consecutive values out of range |
| RGBC_GAINS | Dictionary of RGBC gain values and corresponding field values<br />Keys: 1, 4, 16, 60 |

## Private
| Name | Details |
| ---- | ------- |
| __SLAVE_ADDR | Slave address for sensor |
| __COMMAND_CMD_BIT | Bit used to address command register |
| __COMMAND_TYPE_BITS | Dictionary of protocol used and corresponding field value<br />Keys: "RPT", "AUTO", "SPEC" |
| __COMAND_SF_BITS | Field value for special function interrupt clear |

# Variables
## Public
| Name | Details |
| ---- | ------- |
| self.i2c | I2C object passed from parent |

## Private
| Name | Details |
| ---- | ------- |
| self.__regEnable | What class believes is the contents of the "ENABLE" register |