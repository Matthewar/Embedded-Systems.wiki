This page documents the methods and variables of the class _SensorLib_. ** NOT YET RELEASED **

# Methods

## Public:
| Method | Arguments | Return | Details |
| --- | --- | --- | --- |
| PowerUp(Force=false) | _Force_: (Boolean) Send the signal to the sensor even if program thinks it is already on; Defaults to false. | None | Used to turn on the sensor |
| PowerDown(Force=false) | _Force_: (Boolean) Send the signal to the sensor even if program thinks it is already off; Defaults to false. | None | Used to turn off the sensor |

## Private:
| Method | Arguments | Return | Details |
| --- | --- | --- | --- |
| \_\_init\_\_(): | None | None | Constructor |
| \_\_WriteData(Reg,Data): | _Reg_: Register to be written to<br /> _Data_: Byte to be written to _Reg_ | None | Writes single byte to a register |
| \_\_ReadData(Reg): | _Reg_: Register to be read from | Byte read from _Reg_ | Reads and returns a single byte from a register |

# Variables/Constants

## Public

## Private