
Function for real time 3D animation of mocap data, with sync to audio
Developed by:
Kristian Nymoen, University of Oslo 
fourMs - Music, Mind, Motion, Machines
http://fourms.uio.no


This is an addon to the Motion Capture Toolbox, by Petri Toivianen, University of Jyväskylä

*****************************************************

Using the included example:

1: start the application: mcrtanimate

   in Matlab:
2: cd into the correct directory
3: load('OldBlackMagic.mat')
4: mcrtanimate(OBM1,animpar)

   in the Max GUI:
5: press "play"


Preferably use Matlab R2011b, as I have experienced odd behaviour with older versions of Matlab.
If exploring the Max source patches, please note that they are optimised for Max5. Max6 changes the animation slightly.

*****************************************************


To play back sounds, the mocap struct needs to contain a file name for the sounds. 
For a mocap struct d, the file name should be specified in d.other.soundFile

By default, the sound file folder is a subfolder called "sounds" in the matlab current working folder. If another folder is desired, this must be selected in the Max GUI.


*****************************************************


The Max implementation uses certain objects developed elsewhere:
Lmult by Peter Elsea
OSC-route by Matt Wright, Michael Zbyszynski.
sadam.udpReceiver by Adam Siska 

License: GPL GNU
