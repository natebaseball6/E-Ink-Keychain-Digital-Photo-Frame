# E-Ink-Keychain-Digital-Photo-Frame
A portable Digital Photo Frame in the form of a keychain with an E-ink Display. Powered by a Xiao ESP32-C3

December 27th: The first complete prototype is complete! The Basic Device is completed, and can be seen in the PROTOTYPE-1 folder. Noted below are fixes and improvements I intend to incorporate if I decide to further pursue this project:

1) As of now, the device is held together by tape, glue, and hopes and dreams. Newer designs using the same circuit board should better incorporate it instead of having it haphhazardly held in place by glue and positioned solely through the USB-C port cutout. Newer designs using an updated circuit board may include screws. Future enclosures should incorporate screws. The size of the project should be reduced. I don't anticipate any failures related to this, but this creates problems in any larger-scale production 

2) There is an error in the circuit board design that requires a jumper cable to be soldered to connected two grounded regions. Obviously, this should be remedied in the next circuit board order.

3) There is no waterproofing in the project. While I hypothesize that there would be some level of rain resistance, as a keychain, the device should be waterproof.

4) The process of changing the images the ESP32 has to select from is complicated and bad. A program that completes the process start to finish would be significantly better. As of now, I have to catch the ESP in the 1-second window in which it is awake every thirty second in order to update the code.

