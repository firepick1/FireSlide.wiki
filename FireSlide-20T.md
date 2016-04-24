### FireSlide&trade; Maximus GT2 20T
The FireSlide&trade; Maximus trades precision for speed by using larger GT2 pulleys.
It also sports a wider 20x80mm work platform extrusion.

Maximus will run about 25% faster than [FireSlide-16T Precise](FireSlide-16T) with a light load.
Heavier loads may require lower speeds.
In addition to being potentially faster, the FireSlide-20T may also handle longer slide MakerSlides (25% longer)
according to your software.
With 20-tooth pulleys you will get a theoretical resolution of 0.0125mm/microstep
with 200-step motors and 16-microsteps, which supplies more than enough precision
for most applications. 
Be sure to use a [NEMA11 high-torque](https://www.pololu.com/product/1206) 
stepper to move the higher mass of the 20x80mm work platform extrusion.

<a href=https://raw.githubusercontent.com/wiki/firepick1/FireSlide/images/FSMSNEMA11-20T.jpg>
    <img src=https://raw.githubusercontent.com/wiki/firepick1/FireSlide/images/FSMSNEMA11-20T.jpg height=200px>
</a>
<a href=https://raw.githubusercontent.com/wiki/firepick1/FireSlide/images/FireSlide.jpg>
    <img src=https://raw.githubusercontent.com/wiki/firepick1/FireSlide/images/FireSlide.jpg height=200px>
</a>

[See video](https://youtu.be/oEPeILmZblA)

For more information, consult the [FirePick newsgroup](https://groups.google.com/forum/#!forum/firepick)

### Components

* [MakerSlide Rail](https://www.inventables.com/technologies/makerslide) (choose your length)
* [3DP 20x80 Wide Carriage](FSMSCAR80) with 4 [V-wheels](https://www.inventables.com/technologies/dual-bearing-v-wheel-kit)
* [Universal Work Platform](http://us.misumi-ec.com/vona2/detail/110302684870/) 20x80mm aluminum extrusion compatible with M5 fasteners
* [3DP Optical Endstop flag](FSMSOPTFLAG) for common RepRap optical endstops
* [3DP Nema 11 (20T) Stepper Mount](FSMSNEMA11-20T) for larger pulleys
* [3DP Idler](FSMSIDL) tensions belt with slotted screwdriver
* [GT2 6mm Synchronous Belt Drive](http://reprap.org/wiki/GT2_Timing_Belt) with two 16T pulleys 
* [3DP PCB Clamp](FSXCLAMP)

### Electronics
There are many ways to drive FireSlide. The [video](https://groups.google.com/forum/#!forum/firepick) demonstrates FireSlide
using the following:

* [Arduino Mega 2560](https://www.arduino.cc/en/Main/arduinoBoardMega2560)
* [RAMPS1.4](http://reprap.org/wiki/RAMPS_1.4)
* [DRV8834](https://www.pololu.com/product/2134) low-voltage stepper driver
* [FireStep](https://github.com/firepick1/FireStep/wiki) smooth motion controller {"systv":0.3, "sysmv":8000}
* [NEMA11 high-torque](https://www.pololu.com/product/1206) stepper
* 5V motor power supply to RAMPS 5A pins (11A pins disconnected)

### Assembly
FireSlide assembly presents a puzzle and a paradox.
Although the pieces fit together as shown, you may find yourself wondering
how to fasten the extrusion to the carriage AND tighten the GT2 belt. 
It's easy to tighten either separately, but the carriage blocks the access to
the GT2 belt attachment points. For those of you not interested in solving
fun puzzles, here's a hint:

1. Insert the M5x50mm idler screw through only one (1) of the idler screw holes so that it will tilt and give you room to tighten the GT2 belt
1. Take out the slack in the GT2 belt so that it is not floppy AND not tight. Excess tensioning or looseness at this point will just frustrate you later. 
1. Tighten M3 screws that fix the GT2 belt. Don't worry about GT2 belt stray ends sticking up--they go right into the work platform extrusion channels.
1. Complete idler assembly by using a screwdriver to lever the M5x50 idler screw into position. This is why you don't want excess tightness in the GT2 belt. If you have done the previous steps "just right", you'll find that no other belt tensioning is required. However, if the GT2 belt is still too loose, use the screwdriver slots on to slide the idler away from the extrusion and thereby tighten the belt.
1. Add the V-Wheel M5 nuts to the carriage
1. Slide the 20x80 work platform extrusion onto the extrusion and tighten the M5 screws on the bottom of the carriage to fix the work platform in place.
1. Attach the V-wheels one pair at a time to the carriage and Makerslide. Leave nuts loose until all four are in place.

Once you get the knack of FireSlide assembly, you'll be able to assemble them quickly. For amusement you can keep a disassembled one on hand to torture your friends. "Hey, can you put this together like THAT?"

