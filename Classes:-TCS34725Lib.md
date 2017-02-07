This page documents the methods and variables of the class _TCS34725Lib_. **NOT YET RELEASED**

This class is for interfacing by I2C with the RGB sensor TCS34725.

# Methods
## Public:
| Method | Arguments | Return | Details |
| ------ | --------- | ------ | ------- |
| ClrIntr(): | None | None | Clears interrupt |
| EnableIntrRGBC(): | None | None | Enables interrupt based on RGBC interrupt values |
| DisableIntrRGBC(): | None | None | Disables interrupt based on RGBC interrupt values |
| EnableWaitTimer(): | None | None | Enables wait timer |
| DisableWaitTimer(): | None | None | Disables wait timer |
| EnableRGBC(): | None | None | Enables RGBC detection |
| DisableRGBC(): | None | None | Disables RGBC detection |
| PowerOn(): | None | None | Turns on device |
| PowerOff(): | None | None | Turns off device |
| SetRGBCTiming(mode): | _mode_: (Key<RGBC_INTEG_CYCLES>) Timing mode | None | Chooses integration time for RGBC detection |
| SetWaitTime(wait): | _wait_: (Key<WAIT_TIMES>) Wait time | None | Sets wait time of chip |
| SetRGBCLowIntr(value): | _value_: (Int) Lower interrupt value | None | Sets low interrupt value |
| SetRGBCHighIntr(value): | _value_: (Int) Higher interrupt value | None | Sets high interrupt value |
| SetIntrPers(pers): | _pers_: (Key<PERS_VALUES>) Persistence value | None | Sets interrupt persistence |
| SetWaitLong(): | None | None | Turn on wait long |
| UnsetWaitLong(): | None | None | Turn off wait long |
| SetRGBCGain(gain): | _gain_: (Key<RGBC_GAINS>) Gain to use for RGBC | Set gain of RGBC |
| GetID(): | None | String of chip ID | Gets chip identification |
| GetRGBCClr(): | None | Integer value of clear colour interrupt | Get clear colour interrupt |
| GetRGBCValid(): | None | Whether RGBC has completed an integration cycle | Check RGBC integration cycle completion |
| GetClearDataByte(): | None | Integer value of clear light | Find amount of clear light |
| GetRedDataByte(): | None | Integer value of Red light | Find amount of red light |
| GetGreenDataByte(): | None | Integer value of Green light | Find amount of green light |
| GetBlueDataByte(): | None | Integer value of Blue light | Find amount of blue light |

## Private:
| Method | Arguments | Return | Details |
| --- | --- | --- | --- |
| \_\_init\_\_(i2c): | _i2c_: (I2C object) from parent | None | Constructor: Loads I2C and internal data |
| \_\_WriteData(reg,data,length): | _reg_: (Int) Register to write to<br />_data_: (Int) Data to send<br />_length_: (Int) Length of data in bytes | None | Writes one or two bytes to the chip |
| \_\_ReadData(reg,length): | _reg_: (Int) Register to read from<br />_length_: (Int) Number of bytes to read | (Int) Byte(s) read from chip | Reads one or two bytes from the chip |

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