Welcome to the FireSlide wiki!

FireSlide&trade; is a locally-manufacturable, low-cost 3D-printed (3DP) 
light-duty slider system designed around aluminum extrusions such as 
[MakerSlide](https://www.inventables.com/technologies/makerslide).
As a light-duty slider, FireSlide&trade; is a positioning slider and
is not intended for milling or other applications requiring sideways force.

<a href=https://raw.githubusercontent.com/wiki/firepick1/FireSlide/images/FSMSCAR.jpg>
    <img src=https://raw.githubusercontent.com/wiki/firepick1/FireSlide/images/FSMSCAR.jpg height=200px>
</a>
<a href=https://raw.githubusercontent.com/wiki/firepick1/FireSlide/images/FireSlide.jpg>
    <img src=https://raw.githubusercontent.com/wiki/firepick1/FireSlide/images/FireSlide.jpg height=200px>
</a>

[See video](https://youtu.be/lx9efaf9rH4)

For more information, consult the [FirePick newsgroup](https://groups.google.com/forum/#!forum/firepick)

### Variants
FireSlide is modular. The following are common variants. You can also make up your own variant.

| Model | Comment 
| ----- | -------
| [[FireSlide-16T]] | The original FireSlide provides the highest resolution and features a narrow 20x40 sliding work platform extrusion
| [[FireSlide-20T]] | 25% faster than the original, this FireSlide features a wide 20x80 sliding work platform extrusion

### See Also

* [MakerSlide Rail](https://www.inventables.com/technologies/makerslide) (choose your length)
* [3DP Carriage (20x40 extrusion)](FSMSCAR) and [3DP Carriage (20x80 extrusion)](FSMSCAR80) 
* [V-wheels](https://www.inventables.com/technologies/dual-bearing-v-wheel-kit)
* [Universal Work Platform](http://us.misumi-ec.com/vona2/detail/110302684870/) 20x80mm aluminum extrusion compatible with M5 fasteners
* [3DP Optical Endstop flag](FSMSOPTFLAG) for common RepRap optical endstops
* [3DP Nema 11 Stepper Mount (16T)](FSMSNEMA11) and [3DP Nema 11 Stepper Mount (20T)](FSMSNEMA11-20T)
* [3DP Idler](FSMSIDL) tensions belt with slotted screwdriver
* [GT2 6mm Synchronous Belt Drive](http://reprap.org/wiki/GT2_Timing_Belt) with two 16T pulleys 
* [3DP PCB Clamp](FSXCLAMP)
* [M5 Knob](FSXM5KNOB)

### Electronics
There are many ways to drive FireSlide. The [video](https://groups.google.com/forum/#!forum/firepick) demonstrates FireSlide
using the following:

* [Arduino Mega 2560](https://www.arduino.cc/en/Main/arduinoBoardMega2560)
* [RAMPS1.4](http://reprap.org/wiki/RAMPS_1.4)
* [DRV8834](https://www.pololu.com/product/2134) low-voltage stepper driver
* [FireStep](https://github.com/firepick1/FireStep/wiki) smooth motion controller 
* [NEMA11 standard](https://www.pololu.com/product/1205) or [NEMA11 high torque](https://www.pololu.com/product/1206) steppers will run hot at about 125&deg;F (52&deg;C)
* 5V motor power supply to RAMPS 5A pins (11A pins disconnected)
