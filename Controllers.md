The generic EUC controller electronic board is mainly composed of:
* Microcontroller STM32F103 - is "the brain" of the system
* BLDC controller - include 6 power mosfets and all the circuitry to control them; hall sensors circuit; BEMF circuit; current measurement
* [IMU MPU6050](MPU6050) - the accelerometer and gyroscope
* Buzzer
* LEDs - for indicating the battery status

Picture of a EUC controller electronic board:
![](https://raw.githubusercontent.com/generic-electric-unicycle/documentation/master/images/controller/generic_b/DSC01730.JPG.b9f36f1ddf970ed10bfcb0ea8882c24d.JPG)

## Pictures of electrical signals

Seems there are 2 different ways to control the motor - one for low speed up to medium speed and other for higher speed. The 1st way seems specific to this application were a motor may work at very low speeds and even stopped. The 2nd way seems to be the standard 6 steps trapezoidal control.

1st way, low to medium speed: yellow: phase 1, blue: hall sensor signal.

![](https://raw.githubusercontent.com/generic-electric-unicycle/documentation/master/phase_and_hall-low_speed.bmp)

2nd way, high speed: yellow: phase 1, blue: hall sensor signal.

![](https://raw.githubusercontent.com/generic-electric-unicycle/documentation/master/phase_and_hall-high_speed.bmp)

On the 1st way, when the wheel is stopped, there is a square (duty-cycle is 50%) on all the 3 phases (the signals are in phase) and the frequency is 15.625khz.

Yellow: phase 1, blue: phase 2. Motor stopped:

![](https://raw.githubusercontent.com/generic-electric-unicycle/documentation/master/phase_1_and_phase_2-wheel_stopped-01.bmp)

![](https://raw.githubusercontent.com/generic-electric-unicycle/documentation/master/phase_1_and_phase_2-wheel_stopped-02.bmp)

![](https://raw.githubusercontent.com/generic-electric-unicycle/documentation/master/phase_1_and_phase_3-wheel_stopped.bmp)

The motor rotates to left if duty-cycle lower than 50% and rotates to right if is higher.

Yellow: phase 1, blue: phase 2. Wheel rotating left:

![](https://raw.githubusercontent.com/generic-electric-unicycle/documentation/master/phase_1_and_phase_2-wheel_rotating_left.bmp)

Yellow: phase 1, blue: phase 2. Wheel rotating right:

![](https://raw.githubusercontent.com/generic-electric-unicycle/documentation/master/phase_1_and_phase_2-wheel_rotating_right.bmp)

Yellow: hall sensor 1, blue: hall sensor 2 (signals before the low pass hardware filter):

![](https://raw.githubusercontent.com/generic-electric-unicycle/documentation/master/hall_1_and_hall_2-01.bmp)

![](https://raw.githubusercontent.com/generic-electric-unicycle/documentation/master/hall_1_and_hall_2-02.bmp)

Yellow: phase 1, blue: BEMF signal 1:

![](https://raw.githubusercontent.com/generic-electric-unicycle/documentation/master/phase_1_and_BEMF_1-01.bmp)

![](https://raw.githubusercontent.com/generic-electric-unicycle/documentation/master/phase_1_and_BEMF_1-02.bmp)

![](https://raw.githubusercontent.com/generic-electric-unicycle/documentation/master/phase_1_and_BEMF_1-03.bmp)

![](https://raw.githubusercontent.com/generic-electric-unicycle/documentation/master/phase_1_and_BEMF_1-04.bmp)

----

Please see [MicroWorks 18m/h controller board](https://github.com/generic-electric-unicycle/documentation/wiki/MicroWorks-18km-h-controller-board) page were we are documenting the technical details.

See more picture here: https://github.com/generic-electric-unicycle/documentation/tree/master/images/controller

---

[Generics](Generic_Controller)

[Gotway](Gotway_Controller)