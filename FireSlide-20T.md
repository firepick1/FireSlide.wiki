### FireSlide&trade; Zippy GT2 20T
The zippy version of FireSlide trades precision for speed by using larger GT2 pulleys.
It will run about 25% faster than [FireSlide-16T](FireSlide-16T).
In addition to being faster, the FireSlide-20T may also handle longer slide MakerSlides (25% longer)
according to your software.
With 20-tooth pulleys you will get a theoretical resolution of 0.0125mm/microstep
with 200-step motors and 16-microsteps, which supplies more than enough precision
for most applications. 

<a href=https://raw.githubusercontent.com/wiki/firepick1/FireSlide/images/FSMSCAR.jpg>
    <img src=https://raw.githubusercontent.com/wiki/firepick1/FireSlide/images/FSMSCAR.jpg height=200px>
</a>
<a href=https://raw.githubusercontent.com/wiki/firepick1/FireSlide/images/FireSlide.jpg>
    <img src=https://raw.githubusercontent.com/wiki/firepick1/FireSlide/images/FireSlide.jpg height=200px>
</a>
<a href=https://raw.githubusercontent.com/wiki/firepick1/FireSlide/images/FSMSNEMA11-20T.jpg>
    <img src=https://raw.githubusercontent.com/wiki/firepick1/FireSlide/images/FSMSNEMA11-20T.jpg height=200px>
</a>

[See video](https://youtu.be/lx9efaf9rH4)

For more information, consult the [FirePick newsgroup](https://groups.google.com/forum/#!forum/firepick)

### Components

* [MakerSlide Rail](https://www.inventables.com/technologies/makerslide) (choose your length)
* [3DP 20x80 Wide Carriage](FSMSCAR-W) with 4 [V-wheels](https://www.inventables.com/technologies/dual-bearing-v-wheel-kit)
* [Universal Work Platform](http://us.misumi-ec.com/vona2/detail/110302684870/) 20x80mm aluminum extrusion compatible with M5 fasteners
* [3DP Optical Endstop flag](FSMSOPTFLAG) for common RepRap optical endstops
* [3DP Nema 11 Stepper Mount](FSMSNEMA11-20T) for larger pulleys
* [3DP Idler](FSMSIDL) tensions belt with slotted screwdriver
* [GT2 6mm Synchronous Belt Drive](http://reprap.org/wiki/GT2_Timing_Belt) with two 16T pulleys 
* [3DP PCB Clamp](FSXCLAMP)

### Electronics
There are many ways to drive FireSlide. The [video](https://groups.google.com/forum/#!forum/firepick) demonstrates FireSlide
using the following:

* [Arduino Mega 2560](https://www.arduino.cc/en/Main/arduinoBoardMega2560)
* [RAMPS1.4](http://reprap.org/wiki/RAMPS_1.4)
* [DRV8834](https://www.pololu.com/product/2134) low-voltage stepper driver
* [FireStep](https://github.com/firepick1/FireStep/wiki) smooth motion controller 
* [NEMA11](https://www.pololu.com/product/1205) steppers will run hot at about 125&deg;F (52&deg;C)
* 5V motor power supply to RAMPS 5A pins (11A pins disconnected)
