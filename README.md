# mcrtanimate — 3D animation for MoCap Toolbox

Software for real-time streaming and 3D animation of motion capture data from the MoCap Toolbox for MATLAB, synchronised with audio.

<img width="415" height="290" alt="mcrtanimate" src="https://github.com/user-attachments/assets/f27263ff-ed79-485f-8ccb-dc9bd4a4f07e" />

## About

This software enables real-time streaming of mocap data from the MoCap Toolbox for Matlab, synchronised with audio.

### Instructions

1. Get the [MoCap Toolbox](https://www.jyu.fi/hum/laitokset/musiikki/en/research/coe/materials/mocaptoolbox/) for MATLAB.
2. Start the included application `mcrtanimate`, or use Max5 to open the source file `mcrtanimate.maxpat`.
3. In MATLAB, `cd` into the correct directory.
4. `load('OldBlackMagic.mat')` — this MATLAB workspace contains six mocap recordings.
5. `mcrtanimate(OBM1,animpar)`
6. In the Max GUI, press "play".

### Features

- Realtime display of mocap data structs from the MoCap Toolbox
- Syncing mocap data to audio recording
- Playing at a slower or faster tempo
- Scrubbing back and forth in the mocap recording
- Looping parts of the mocap recording

A video demonstration is included in this repository (`video/mcrtanimate.mov`).

### Acknowledgments

- Built with Max 6 by Cycling '74.
- Uses Lmult by Peter Elsea, OSC-route by Matt Wright & Michael Zbyszynski, sadam.udpReceiver by Adam Siska.

## Download

See the [Releases](../../releases) page for the full set of files, including examples (Mac).

## Requirements

- Matlab with the MoCap Toolbox
- Max 5/6 (for the source patch) or the included standalone application

## Credits

- Author: [Kristian Nymoen](http://folk.uio.no/krisny)
- Version 1.00, dated 09.07.2012
- Developed 2012
- License: GNU GPL

Developed at the fourMs Lab, Department of Musicology, University of Oslo.

---

*Migrated from the [fourMs Lab](https://www.uio.no/ritmo/english/research/labs/fourms/) website, University of Oslo.*
