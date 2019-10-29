**We're going to connect TT motors to the motor shield.**

---

<img src="https://raw.githubusercontent.com/bronzenose/meclub/master/wiki-images/TwoWheelerSketch.jpg"  height="200" align="right">

We're going to make a two-wheel remote truck like this one.  Yours will have bigger wheels.

1) Solder Wires to the Motors;
2) Screw Wires into Motor Shield;
3) Add the batteries (if you haven't already) and a Jumper; and
4) Program with a remote control program.

## Supplies

Collect the following supplies:
* Two motors;
* Two wheels
* Wire (any colors, but two colors is helpful).  The wire should be "22AWG solid core" on rolls as pictured.
* One battery holder

<img src="https://raw.githubusercontent.com/bronzenose/meclub/master/wiki-images/tt-motors-and-wheels.jpg"  height="200"> <img src="https://raw.githubusercontent.com/bronzenose/meclub/master/wiki-images/tt-motors-hookup-supplies.jpg"  height="200">

## Solder Wires to the Motors

### Cut and strip four pieces of wire

Cut four pieces of wire (2 wires for each of 2 motors = 4 wires).  They should be about as long as the battery holder and motor together (about 5 inches).

<img src="https://raw.githubusercontent.com/bronzenose/meclub/master/wiki-images/tt-motor-wire-length.jpg"  height="200"> <img src="https://raw.githubusercontent.com/bronzenose/meclub/master/wiki-images/strip-quarter-inch-solid-core.jpg"  height="200">

Strip about a quarter of an inch of both ends of all four wires (strip **eight** ends).

### How to Strip Wire

<img src="https://raw.githubusercontent.com/bronzenose/meclub/master/wiki-images/wire-strippers.jpg"  height="150" align="right">

We have three kinds of wire strippers. Use whichever you like best.  The red Radioshack strippers are "self adjusting" so you don't need to worry about how thick your wire is.  The other two depend on you putting the wire in the right place for its diameter.

---

| Open the handles | Pinch | Squeeze Hard |
| :---: | :---: | :---: |
| <img src="https://raw.githubusercontent.com/bronzenose/meclub/master/wiki-images/using-radioshack-strippers-0.jpg"  height="200"> | <img src="https://raw.githubusercontent.com/bronzenose/meclub/master/wiki-images/using-radioshack-strippers-1.jpg"  height="200"> | <img src="https://raw.githubusercontent.com/bronzenose/meclub/master/wiki-images/using-radioshack-strippers-2.jpg"  height="200"> |

---

| Red strippers | Use Hole "22" | Squeeze then Pull Wire |
| :---: | :---: | :---: |
| <img src="https://raw.githubusercontent.com/bronzenose/meclub/master/wiki-images/wire-strippers-chp.jpg"  height="200"> | <img src="https://raw.githubusercontent.com/bronzenose/meclub/master/wiki-images/using-chp-strippers-0.jpg"  height="200"> | That takes two hands so I don't have a photo! :smiley:  |

---

| Blue strippers | Use Smallest Hole | Squeeze Hard |
| :---: | :---: | :---: |
| <img src="https://raw.githubusercontent.com/bronzenose/meclub/master/wiki-images/wire-strippers-stripmaster.jpg"  height="200"> | <img src="https://raw.githubusercontent.com/bronzenose/meclub/master/wiki-images/using-stripmaster-strippers-0.jpg" height="200"> | <img src="https://raw.githubusercontent.com/bronzenose/meclub/master/wiki-images/using-stripmaster-strippers-1.jpg"  height="200"> |

---

### Now Bend Four Hooks in the Stripped Wires

Bend a hook in **one** end of **each** wire (bend **four** hooks).

---

| 1 Grip | 2 Bend | 3 Pinch | 4 Squeeze |
| :---: |  :---: |  :---: |  :---: |
| <img src="https://raw.githubusercontent.com/bronzenose/meclub/master/wiki-images/solid-core-bend-hook-0.jpg"  height="200" align="right"> | <img src="https://raw.githubusercontent.com/bronzenose/meclub/master/wiki-images/solid-core-bend-hook-1.jpg"  height="200" align="right"> |<img src="https://raw.githubusercontent.com/bronzenose/meclub/master/wiki-images/solid-core-bend-hook-2.jpg"  height="200" align="right"> | <img src="https://raw.githubusercontent.com/bronzenose/meclub/master/wiki-images/solid-core-bend-hook-3.jpg"  height="200" align="right"> |

### Solder Wires to TT-Motors

The motors have solder tabs on one side.  The tabs have little holes in them for the hooks we made.

<img src="https://raw.githubusercontent.com/bronzenose/meclub/master/wiki-images/tt-motor-solder-tabs.jpg"  height="200"> <img src="https://raw.githubusercontent.com/bronzenose/meclub/master/wiki-images/tt-motor-with-wires-ready-to-solder.jpg"  height="200">

Wiggle the hooked ends of the wires into the solder tabs on the motors.  They should lead away from the yellow end of the motor so that they don't accidentally touch the metal case of the motor.

Now solder them in place.

## Screw Wires into Motor Shield

Find a small screwdriver.  Flat head (shaped like -) or phillips (shaped like +). Use the biggest screwdriver that will fit.

When you use a screwdriver, push down firmly as you turn.  If you don't push down firmly then the screwdriver lifts out of the slots and mangles the top of the screw.

Take two wires from one motor and screw them into the two leftmost screw terminals (the ones with yellow wires in the picture).  It doesn't matter which way round they go.  Use the screwdriver to loosen the screws and then insert the wire.

Tighten the screw down on the wire.  Give the wire a tug: it should not come out.  If it comes out, try again and tighten a little harder.

<img src="https://raw.githubusercontent.com/bronzenose/meclub/master/wiki-images/small-screwdrivers.jpg"  height="200"> <img src="https://raw.githubusercontent.com/bronzenose/meclub/master/wiki-images/motorshield-motor-screw-terminals.jpg"  height="200"> <img src="https://raw.githubusercontent.com/bronzenose/meclub/master/wiki-images/screwdriver-screw-terminal.jpg"  height="200">

## Add the Batteries and Jumper

<img src="https://raw.githubusercontent.com/bronzenose/meclub/master/wiki-images/MotorShield-BatteryHookup.jpg"  height="200" align="right">

Make sure at least one battery is missing before you work with the battery holder.  Do not put all four batteries into the holder until you have made a circuit with the loose red and black wires.  
If you have already hooked up the batteries then you can skip this.  Otherwise, now is the time to screw in the battery wires.  This time **the colors matter**: BLACK on the OUTSIDE (the rightmost screw terminal), RED NEXT to black.

The motor shield allows us to use different power for the motors and the microcontroller, or use the same for both.  We will to use the same for both.  To do that, we join the two power circuits using a **jumper**. Push the jumper over the two pins as shown. One is labeled `VIN` and the other `VM` (M for Motor) so our jumper will join these two together.

<img src="https://raw.githubusercontent.com/bronzenose/meclub/master/wiki-images/header-jumpers.jpg"  height="100"> <img src="https://raw.githubusercontent.com/bronzenose/meclub/master/wiki-images/motorshield-jumper-wide.jpg"  height="200"> <img src="https://raw.githubusercontent.com/bronzenose/meclub/master/wiki-images/motorshield-jumper-close.jpg"  height="200">

## Program with a Remote Control Program

This is a bit of a chore so come to me and I'll program it for you.  The source code, [`WiFiTruck`](https://github.com/bronzenose/meclub/tree/master/TwoWheeler/WiFiRCTruck) is here on github for downloading.
