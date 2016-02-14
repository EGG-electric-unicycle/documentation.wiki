This generic EUC was bought on Ebay and was really cheap (280€ including the tax and shipping to Portugal, on January 2016).

It is underpowered and slow, even if the battery, motor and controller board seem to be similar with other more powerful generic EUCs. As a guess, seems that the lack of power is due to a low current configuration on the firmware.

Although the board uses [GD32F130 microcontroller](http://www.gigadevice.com/product-category/15.html), which is a chinese clone of STM32F103 microcontroller ([See more here about this.](https://endless-sphere.com/forums/viewtopic.php?f=35&t=71867)), it is very similar with other generic EUC boards:

![](https://raw.githubusercontent.com/generic-electric-unicycle/documentation/master/Generic_EUC-2016.01/generic_EUC-2016.01-01.jpg)

![](https://raw.githubusercontent.com/generic-electric-unicycle/documentation/master/Generic_EUC-2016.01/generic_EUC-2016.01-04.jpg)

![](https://raw.githubusercontent.com/generic-electric-unicycle/documentation/master/Generic_EUC-2016.01/generic_EUC-2016.01-02.jpg)

![](https://raw.githubusercontent.com/generic-electric-unicycle/documentation/master/Generic_EUC-2016.01/generic_EUC-2016.01-03.jpg)

Also the board have a 4 pin header for "F_WRITE" and another for "DEBUG" that I bet is the serial port connection!!! There is no data out on the debug port while the firmware is running.

## Pictures of electrical signals

Yellow: hall sensor signal. Blue: motor phase 1 signal. The motor was running at a "high speed". The duty-cycle of the PWM signal were almost 95%:

![](https://raw.githubusercontent.com/generic-electric-unicycle/documentation/master/Generic_EUC-2016.01/generic_EUC-2016.01-osci_01.bmp)

![](https://raw.githubusercontent.com/generic-electric-unicycle/documentation/master/Generic_EUC-2016.01/generic_EUC-2016.01-osci_02.bmp)

Here we can see that there is a linear transition of the duty-cycle value, when the change on the hall sensor value. This is the first time I see such linear transition on a generic EUC:

![](https://raw.githubusercontent.com/generic-electric-unicycle/documentation/master/Generic_EUC-2016.01/generic_EUC-2016.01-osci_03.bmp)

![](https://raw.githubusercontent.com/generic-electric-unicycle/documentation/master/Generic_EUC-2016.01/generic_EUC-2016.01-osci_04.bmp)

![](https://raw.githubusercontent.com/generic-electric-unicycle/documentation/master/Generic_EUC-2016.01/generic_EUC-2016.01-osci_05.bmp)

![](https://raw.githubusercontent.com/generic-electric-unicycle/documentation/master/Generic_EUC-2016.01/generic_EUC-2016.01-osci_06.bmp)

Here the PWM frequency:

![](https://raw.githubusercontent.com/generic-electric-unicycle/documentation/master/Generic_EUC-2016.01/generic_EUC-2016.01-osci_07.bmp)

Yellow: motor phase 1 signal. Blue: motor phase 2 signal. Here the motor was stopped:

![](https://raw.githubusercontent.com/generic-electric-unicycle/documentation/master/Generic_EUC-2016.01/generic_EUC-2016.01-osci_08.bmp)

And here with some rotation:

![](https://raw.githubusercontent.com/generic-electric-unicycle/documentation/master/Generic_EUC-2016.01/generic_EUC-2016.01-osci_09.bmp)