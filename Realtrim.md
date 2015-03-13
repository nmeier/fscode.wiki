![](https://github.com/nmeier/fscode/blob/master/modules/realtrim/doc/TrimWheel.png?raw=true)
![](https://github.com/nmeier/fscode/blob/master/modules/realtrim/doc/SimTrimWheel.png?raw=true)

# Introduction

RealTrim is a FS module that offers an improved, dare I say "realistic", trimming experience. It's operated by holding down a button while the sim-pilot moves the joystick from deflection to neutral: the trimming out movement. In that short moment the movement of the joystick is converted into movement of the trim wheel.
Trimming in the Real World

There's one important aspect about trimming in real-life: back/forward pressure on the elevator applied by the pilot is trimmed out by one operation: i.e. moving the trim-wheel.

There's no second movement required like pushing/pulling on the yoke. The yoke stays at its current position as the forces on the elevator are trimmed out.

The pilot immediately knows whether the plane is trimmed for the current configuration as he can feel whether the stick still wants to move or not. Typically it takes me one swift (analog) movement to trim my Cessna 172 into a (say) 10 deg climb after rotation and maybe two half-rotations of the wheel to trim her for an approach after reducing power on downwind.

The aircraft keeps it current pitch configuration until re-trimming is required because of airspeed changes (oscillation et al).

# Trimming in Flight Simulator

When flying straight and level a slight movement of the trim wheel is enough to change the planes configuration into a slight ascend or descend. This maps nicely to flying a simulator where one or two taps of a trim-key delivers the same result.

This is different for more drastic pitch configuration changes e.g. after takeoff or during approach and landing. Joystick input is required but the sim-pilot who most-likely owns one with a hardware-based neutral position - enforced by a spring.

It's easy to see that no computer program can change that physical aspect of the joysticks characteristics so the pilot has to return the joystick to its center position (ignoring force feedback joysticks here).

Thus if the sim-pilot wants to trim out the forces on his joystick he pushes/pulls it back to neutral and observes the pitch changing. At the same time he tries to apply sufficient opposing trim via key/button taps.

The result is a wobbly best-effort excuse for trimming where one analog smooth motion is translated into an unknown number of clicks while the plane starts to enter the normal oscillating phase of airspeed/pitch changes.

# Trimming with RealTrim

With RealTrim the sim-pilot uses his joystick as desired. If he wants to trim out the plane he simply presses the trim-button and moves the joystick back to neutral. RealTrim converts the current elevator deflection into trim as the sim-pilot smoothly pushes forward or backwards.

While RealTrim is active the joystick practically becomes the trim-wheel. When the sim-pilot releases the trim button in neutral the trim-wheel is exactly where it needs to be.

As some have noticed of course RealTrim's operations is not realistic in terms of THE movement that the pilot has to perform. As described above in the real-world trimming is done via the trim-wheel (or electronic trim buttons) which doesn't require a change in stick deflection.

RealTrim though is accurate in terms of the number of movements that have to be performed. The pilot moves one device for trim (the joystick) with a predictable result.

In MS Flight Simulator's default trim procedure the pilot performs two movements: the joystick is centered and trim-buttons are clicked.

Which leaves RealTrim as the better alternative with a more predictable result.

# Compatibility

RealTrim is packaged in two versions - one for FS9/2004 (RealTrim.zip) and one for FSX SP2 (RealTrimX.zip). Please make sure to update FSX with SP2 available [here](http://www.microsoft.com/downloads/details.aspx?displaylang=en&FamilyID=204fee1e-f8de-4b21-9a32-5a41a3e27ff0) to assure compatibility.

# Installation

Please follow the packaged installation instructions.

# Operations

For normal operations simply use the joystick as usual putting the plane into the desired pitch configuration (e.g. pulling on the stick for 10 deg pitch). Then press and hold the trim-button and smoothly move the joystick back into its neutral position.

RealTrim will operate the trim-wheel according to the movement of the joystick (e.g. backwards while you move the joystick forward into an unloaded position). You're effectively steering the trim-wheel at this point.

Once the joystick's neutral position is reached, release the trim-button and check the achieved pitch configuration. Repeat if necessary for immediate corrections or re-trim once the airspeed adjusts and the aircraft needs to be reconfigured.

# Options

> RealTrim|Trim Button...

Press the desired joystick button to be used as trim-button (ESC to cancel).

> RealTrim|Adjust Trim Increments

FS9 only

The default delta per trim-click in Flight Simulator seems coarse grained and not applicable to all planes leading to big changes in attitude (I believe the trim key is converted into input axis changes instead of elevator deflection).

With this option enabled RealTrim takes over the trim keys and applies a 1 degree elevator trim deflection change per click. This seems to work better for fine adjustments while keeping larger trim changes fast enough.

> RealTrim|Use Mouse Wheel Trimming

FS9 only

Every click of the mouse's trim wheel is converted into one degree of appropriate elevator trim deflection. Note that the trim wheel cannot be used for other tasks (e.g. cockpit related like radio frequency changes) - use either Shift- or Ctrl-modifiers to use trim-wheel for in-cockpit manipulations 