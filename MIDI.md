* [The Hairless MIDI to Serial Bridge](http://projectgus.github.io/hairless-midiserial/).
* [MIDI Monitor](https://www.snoize.com/MIDIMonitor/) is an app to display MIDI signals going in and out of your Mac.
* [Arduino. MIDI Note Player](https://www.arduino.cc/en/Tutorial/Midi)
* [LAB: MIDI output using an Arduino](https://itp.nyu.edu/physcomp/labs/labs-serial-communication/lab-midi-output-using-an-arduino/).
* [HIDUINO](http://www.dimitridiakopoulos.com/hiduino.html)
* https://github.com/ddiakopoulos/hiduino
* [MIDI for the Arduino](https://www.youtube.com/playlist?list=PL4_gPbvyebyH2xfPXePHtx8gK5zPBrVkg). YouTube.
* [Arduino MIDI Library](https://github.com/FortySevenEffects/arduino_midi_library).
* [MIDI playback on Mac OS X](https://github.com/wbsoft/frescobaldi/wiki/MIDI-playback-on-Mac-OS-X).
* [MIDI Note Numbers for Different Octaves](http://www.electronics.dit.ie/staff/tscarff/Music_technology/midi/midi_note_numbers_for_octaves.htm).

### Android
* https://github.com/googlesamples/android-MidiSynth

### Quick Start (OS X)
1. [Follow the `Getting Started`section (Hairless MIDI)](http://projectgus.github.io/hairless-midiserial/).
2. Enable the `IAC` virtual MIDI port.
  * Open the OS X built-in `Audio MIDI Setup` application (under Applications->Utilities.)
  * Choose `Show MIDI Window` from the Window menu.
  * Double-click the `IAC Driver` in the MIDI window.
  * Check the `Device is online` box in the dialog that appears.
  * Go back to Hairless MIDI<->Serial and there should be a new `IAC Bus` option in the dropdown. The other MIDI program should also see the IAC bus option.
3. Open `GarageBand`and have fun! :)

### SoundFonts
* https://sites.google.com/site/soundfonts4u/
* http://www.synthfont.com/links_to_soundfonts.html

### fluidsynth

```
fluidsynth -i SGMv2.01-JN-SMPv1.1.sf2 Frank_Sinatra_-_More.mid 
```

* [Building a MIDI Synth With a Raspberry Pi](http://andrewdotni.ch/blog/2015/02/28/midi-synth-with-raspberry-p/).

### MIDI on Linux
* [Ted's Linux MIDI Guide](http://tedfelix.com/linux/linux-midi.html).