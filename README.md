# mcrtanimate — 3D animation for MoCap Toolbox

Software for real-time streaming and 3D animation of motion capture data from the MoCap Toolbox for Matlab, synchronised with audio.

## About

This software enables realtime streaming of mocap data from the MoCap Toolbox for Matlab, synchronised with audio.

### Instructions

1. Get the [MoCap Toolbox](https://www.jyu.fi/hum/laitokset/musiikki/en/research/coe/materials/mocaptoolbox/) for Matlab.
2. Start the included application `mcrtanimate`, or use Max5 to open the source file `mcrtanimate.maxpat`.
3. In Matlab, `cd` into the correct directory.
4. `load('OldBlackMagic.mat')` — this Matlab workspace contains six mocap recordings.
5. `mcrtanimate(OBM1,animpar)`
6. In the Max GUI, press "play".

### Features

- Realtime display of mocap data structs from the MoCap Toolbox
- Syncing mocap data to audio recording
- Playing at slower or faster tempo
- Scrubbing back and forth in the mocap recording
- Looping parts of the mocap recording

A video demonstration is included in this repository (`video/mcrtanimate.mov`).

### Acknowledgments

- Built with Max 6 by Cycling '74.
- Uses Lmult by Peter Elsea, OSC-route by Matt Wright & Michael Zbyszynski, sadam.udpReceiver by Adam Siska.

## Download

See the [Releases](../../releases) page for the full file set, including examples (Mac).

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
