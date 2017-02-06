This page documents the methods and variables of the class _TSL2561Lib_. **NOT YET RELEASED**

This class is for interfacing by I2C with the lux sensor TSL2561.

# Methods

## Public:
| Method | Arguments | Return | Details |
| ------ | --------- | ------ | ------- |
| PowerUp(Force=false) | _Force_: (Boolean) Send the signal to the sensor even if program thinks it is already on; Defaults to false. | None | Used to turn on the sensor |
| PowerDown(Force=false) | _Force_: (Boolean) Send the signal to the sensor even if program thinks it is already off; Defaults to false. | None | Used to turn off the sensor |
| SetGainMode(Mode) | _Mode_: (SensorLib.GainMode/Boolean) Choose gain mode (true = SensorLib.X16, false = SensorLib.X1) | None | Used to change the gain mode of the ADCs |
| GetGainMode() | None | Boolean, true = SensorLib.X16, false = SensorLib.X1 | Gets current gain mode |
| SetIntrpThreshold(Low, High) | _Low_: (0 \<= int \<= 255/None) If not None, new lower threshold<br />_High_: (0 \<= int \<= 255/None) If not None, new higher threshold | None | Sets upper and/or lower threshold for interrupts |
| GetIntrpLowThreshold() | None | Lower threshold value | Gets lower interrupt threshold value |
| GetIntrpHighThreshold() | None | Higher threshold value | Gets higher interrupt threshold value |
| GetPartNumber() | None | Part Number of sensor | As detailed |
| GetRevNumber | None | Revision Number of sensor | As detailed |
| ReadADC0() | None | Byte array of ADC0 | Value of sensor for visible and IR light |
| ReadADC1() | None | Byte array of ADC1 | Value of sensor for just IR light |

## Private:
| Method | Arguments | Return | Details |
| --- | --- | --- | --- |
| \_\_init\_\_(i2c,addr="FLOAT"): | _i2c_: (I2C object) from parent<br />_addr_: (String) State of ADDR pin, see SLAVE_ADDRS dictionary; Defaults to float. | None | Constructor: Loads I2C |
| \_\_WriteData(Reg,Data): | _Reg_: Register to be written to<br /> _Data_: Byte to be written to _Reg_ | None | Writes single byte to a register |
| \_\_ReadData(Reg): | _Reg_: Register to be read from | Byte read from _Reg_ | Reads and returns a single byte from a register |

# Constants
## Public
| Name | Details |
| ---- | ------- |
| INTERNAL_REGISTER | Dictionary of register names and associated addresses<br />Keys: "CONTROL", "TIMING", "THRESLOWLOW", "THRESHIGHLOW", "THRESHIGHHIGH", "INTERRUPT", "CRC", "ID", "DATA0LOW", "DATA0HIGH", "DATA1LOW", "DATA1HIGH" |
| GAIN_MODE | Dictionary of gain modes<br />Keys: "X1", "X16" |
| INTEG_TIME | Dictionary of integration times and associated field values<br />Keys: "13.7ms", "101ms", "402ms", "MAN" |
| INTR_CTRL_SEL | Dictionary of interrupt modes<br />Keys: "OFF", "LVL", "SMB", "TST" |
| INTR_PERS_SEL | Array of interrupt persistence modes<br />Indices: 0 - every AC cycle generates interrupt; 1 - Any value outside of threshold range; 2 to 15 - number of integration time periods out of range generate a interrupt |
| SLAVE_ADDRS | Dictionary of slave pin connections and associated addresses<br />Keys: "GND", "FLOAT", "VDD" |

## Private
| Name | Details |
| ---- | ------- |
| __COMMAND_BIT | B used to access command register |
| __WORD_BIT | Bit in command register used to use word protocol in I2C |
| __INTR_CLR_BIT | Bit in command register used to clear interrupt |
| self.__SLAVE_ADDR | Slave address selected for this class' sensor |

# Variables
## Public
| Name | Details |
| ---- | ------- |
| self.i2c | I2C object passed to class |

## Private
| Name | Details |
| ---- | ------- |
| self.__deviceOn | Whether device is on or off |
| self.regTiming | What class believes is the contents of the "Timing" register |
| self.regIntrCtrl | What class believes is the contents of the "Interrupt Control" register |