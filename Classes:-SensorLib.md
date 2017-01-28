This page documents the methods and variables of the class _SensorLib_. **NOT YET RELEASED**

# Methods

## Public:
| Method | Arguments | Return | Details |
| --- | --- | --- | --- |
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
| \_\_init\_\_(): | None | None | Constructor: Starts I2C |
| \_\_del\_\_(): | None | None | Destructor: Ends I2C |
| \_\_WriteData(Reg,Data): | _Reg_: Register to be written to<br /> _Data_: Byte to be written to _Reg_ | None | Writes single byte to a register |
| \_\_ReadData(Reg): | _Reg_: Register to be read from | Byte read from _Reg_ | Reads and returns a single byte from a register |

# Variables/Constants

## Public

## Private