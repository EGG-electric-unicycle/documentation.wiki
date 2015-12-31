The generic EUC controller electronic board is mainly composed of:
* Microcontroller STM32F103 - is "the brain" of the system
* BLDC controller - include 6 power mosfets and all the circuitry to control them; hall sensors circuit; BEMF circuit; current measurement
* [IMU MPU6050](MPU6050) - the accelerometer and gyroscope
* Buzzer
* LEDs - for indicating the battery status

Picture of a EUC controller electronic board:
![](https://raw.githubusercontent.com/generic-electric-unicycle/documentation/master/images/controller/generic_b/DSC01730.JPG.b9f36f1ddf970ed10bfcb0ea8882c24d.JPG)

## Pictures of electrical signals

Seems there are 2 different ways to control the motor - one for low speed and other for higher speed.

Phase 1 and hall signal at low speed:

![](https://raw.githubusercontent.com/generic-electric-unicycle/documentation/master/phase_and_hall-low_speed.bmp)

Phase 1 and hall signal at high speed:

![](https://raw.githubusercontent.com/generic-electric-unicycle/documentation/master/phase_and_hall-high_speed.bmp)

When the wheel is stopped, the duty-cycle is 50% and the signals are in phase for the 3 phases.

Phase 1 and phase 2 with wheel stopped:

![](https://raw.githubusercontent.com/generic-electric-unicycle/documentation/master/phase_1_and_phase_2-wheel_stopped-01.bmp)

![](https://raw.githubusercontent.com/generic-electric-unicycle/documentation/master/phase_1_and_phase_2-wheel_stopped-02.bmp)

![](https://raw.githubusercontent.com/generic-electric-unicycle/documentation/master/phase_1_and_phase_3-wheel_stopped.bmp)


----

Please see [MicroWorks 18m/h controller board](https://github.com/generic-electric-unicycle/documentation/wiki/MicroWorks-18km-h-controller-board) page were we are documenting the technical details.

See more picture here: https://github.com/generic-electric-unicycle/documentation/tree/master/images/controller

---

[Generics](Generic_Controller)

[Gotway](Gotway_Controller)