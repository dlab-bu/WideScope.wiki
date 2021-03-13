

### 1. Main housing. 

Print the mesoscope housing parts from the supplied 3D .STL files. Each scope will require one main housing, front and rear side panels (printed along with the main housing), and two lens covers (printed separately). Covers and panels will be attached after the optical components have been inserted.  Some minor smoothing and/or filing may be needed to remove rough edges remaining from the print process.


![](https://github.com/dlab-bu/WideScope/blob/main/zBuildGuideImages/f0_housing_components.jpg)



### 2. Imaging optics. 

Insert the 8 lenses into the housing, oriented as in the diagram. It will be easiest to add the left- and right-most elements first (elements #1 and #8, immediately adjacent to the excitation LED tower and sensor platform). Ensure that all lenses are precisely vertically oriented and co-aligned, and fasten each to the housing with a small drop of cyanoacrylate on the side of the lens.

![](https://github.com/dlab-bu/WideScope/blob/main/zBuildGuideImages/f1_lenses.jpg)


### 3.  Dichroics and filters.

Insert the two shortpass dichroic mirrors into the 45 degree slots. In the LED tower section (left), the coated surface should be oriented down towards the sample so that emitted light from the brain is reflected back towards the lenses.  In the  rear sensor section (right), the coated surface should be oriented up to reflect emitted fluorescence towards the sensor platform.

Insert the excitation filter in the middle horizontal slot immediately above the dichroic in the LED tower, with the directional marker pointing up towards  the LED. Insert the emission filter in the horizontal slot immediately below the sensor platform, with the directional marker pointing down towards the dichroic.

![](https://github.com/dlab-bu/WideScope/blob/main/zBuildGuideImages/f2_dichroics_filters.jpg)

Care should be taken at this step to avoid scratching the filter surfaces. Forceps with soft tips are recommended.  The filters will usually fit firmly in place without movement, but can be attached to the housing with a small drop of cyanoacrylate or UV cement if needed.   


### 4. Excitation LED collimation. 

Insert the collimating lens in the topmost horizontal slot immediately above the emission filter, with the convex side of the lens facing up towards the LED.

Insert the half-ball lens in the round opening at the top of the LED tower with the convex side facing downward towards the other optics, and carefully fix in place using a small drop of cement.

![](https://github.com/dlab-bu/WideScope/blob/main/zBuildGuideImages/f3_excitationPath.jpg)


### 5. LED excitation source and side panels

Solder two wires to the LED contacts, leaving ~35-40 mm for . Insert the LED at the top of the housing all 3 walls of the holder (a).  Fasten in place using a small amount of UV dental acrylic contacting the sides of the housing.  

Attach the front and rear side panels and fasten in place with a small drop of UV acrylic.  Seal the edges to light and dust using black nail polish.

![](https://github.com/dlab-bu/WideScope/blob/main/zBuildGuideImages/f4_LED_panels.jpg)

### 6. Sensor board and adapter.

Solder the pins on the base of the female Hirose connector to the matching pads on the breakout PCB. Secure further with UV cement. Solder the signal and ground connections of the sensor PCB to pins 5 and 7 of the breakout adapter, respectively, and attach the adapter on top of the sensor with UV cement.  Insert the sensor assembly  into the matching platform of the housing and fasten with a few drops of UV cement.

![](https://github.com/dlab-bu/WideScope/blob/main/zBuildGuideImages/f5_sensorPCB.jpg)

Note that you can use any connector/cable system you prefer.  We find the Hirose models used here provide a good balance of light weight, ease of insertion, stability during movement, and expandability for other readouts such as accelerometers, etc.

### 7. LED connections and heat sink.

Solder the (+) and (-) LED leads to pins 1 and 3 on the Hirose breakout adapater PCB. Attach the heat sink on top of the LED with a generous amount of UV cement and seal with black nail polish. 

![](https://github.com/dlab-bu/WideScope/blob/main/zBuildGuideImages/f7b_completed.jpg)

Check alignment and performance of the finalized scope by plugging into a DAQ system and imaging a test sample.  
