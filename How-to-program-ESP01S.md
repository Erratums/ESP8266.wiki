[![](https://github.com/Erratums/ESP8266/blob/master/images/esp01-progrm.png)](https://erratums.com/ocart2/index.php?route=product/product&product_id=82)

### Buy online now
- [Buy from our store](https://erratums.com/ocart2/index.php?route=product/product&product_id=82)
- [Buy from Amazon](https://www.amazon.in/dp/B07SGGGX9H?m=A3HAGIAPX2OISQ)

## About ESP01 programmer 
* Most of the ESP01 programmer is using CH3x IC. You need to install additional driver for this. [Download CH3x driver](https://erratums.com/Downloads/Softwares/CH34x_Install_Windows_v3_4.zip)
* 1 main difference between the `ESP01` and `ESP01S` is that, we need an additional 10K pull-up resistor for `ESP01` to enable it [for CH_PD]. 
* The programmer designed for ESP01S won't have this pull-up resistor. So we need to solder it. [10K resistor b/w CH_PD and 3.3v]
* The above device has 2 modes which can be adjusted using the slide switch 
  * Programming Mode
  * Development Mode

## Programming esp01s from Arduino IDE
* Once the driver software is installed properly, plug the esp01s to programmer 
* Connect the programmer to USB
