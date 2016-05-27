### Flywheel for 16mm pulley (e.g., GT2 20T)

* [3DP STL](https://github.com/firepick1/FireSlide/blob/master/Makerslide/STL/FLY16.stl)

<a href=https://raw.githubusercontent.com/wiki/firepick1/FireSlide/images/FLY16.jpg>
    <img src=https://raw.githubusercontent.com/wiki/firepick1/FireSlide/images/FLY16.jpg height=200px>
</a>

### Function
3DP cylinder wound with two layers of dense wire (e.g., 16-18AWG copper wire) provides sufficient
[moment of inertia](https://en.wikipedia.org/wiki/Moment_of_inertia)
to act as a [flywheel for dampening rough mid-range resonances](https://youtu.be/oq9JlByPuo8)
that can cause step loss during
start/stop phases of a stepper movement. 

Moment of inertia about an axis is given as sum of mass times square of radius. Wire wound around a cylinder
therefore provides maximum moment of inertia for the mass of the wire. The wire is wound in two separate layers, each
fixed at its endpoints by embedding wire ends to provided holes in the flywheel. 
First layer of wire is wound clockwise and second layer
counter-clockwise to keep layers from tangling with each other. 
Copper is recommended for density, but other wire may work as well.

Symmetrically opposed pair of M3 screws secure flywheel to 16mm pulley at any unobstructed surface 
(avoid threads of pulley set-screw holes).

Flywheel works best with NEMA14 stepper motors.

### Requires

* M3 screw with socket cap or M3 set screw (2)
* M3 nut (2)
* 1-1.3mm bare copper wire (about 150mm)

### Assembly

Stepper drive pulleys can be mounted in either of two directions, but the flywheel can only be mounted
on a pulley whose teeth are closest to the motor. 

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
* [Flywheel for 16mm pulley](FLY16)
* [Flywheel for 5mm shart](FLYN17-5)
