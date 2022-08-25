A lua script to convert FamiTracker modules to midi files.  
Currently forked by [@ExecThTs](https://github.com/ExecThTs) and being improved.  
Found a problem or have a suggestion? Please share by [opening a new issue](https://github.com/ExecThTs/ft-misc-utils/issues/new).

## Current features 
- Will convert entire pattern data and some effects
  - Arps are turned into polyphonic notes
  - Various track settings (speed, tempo, time signature) are followed
- 0CC-FT features (eg. groove) are mostly compatible

## Additional options  
- Treat channel volumes as-is rather than as note velocity
- Map a tracker channel to a MIDI channel
- Map a DPCM sample to a MIDI percussion note
- Add time signatures to output
- Chabge the number of MIDI ticks per quarter note (default 96)
- Loop the track in the export (default is 2 loops)
- Change the time multiplier (set exactly or divide)
- Map an instrument on the noise channel to a MIDI percussion note
- Map an instrument to a MIDI instrument
- Treat a DPCM sample as a melodic note
- Choose a different track from the module
- Change chip master volumes
- Change the volume of a specific channel
- 🆕 Various instrument and note volume processing options:
  - 🆕 ADSR modelling:
    Uses the middle section starting/ending volume, depending on the volume slope.  
    A volume loop or a level before a release will be considered if either exists. Otherwise uses starting volume if the volume sequence is 'descending' (decay-sustain/release), ending volume if the volume sequence is 'ascending' (attack).  
    If the resulting velocity would be zero then the average of the middle section will be taken.
  - 🆕 Treat beginning or average of an instrument volume sequence as note velocity
- Recognize specified instruments as tie notes
- Force notes to use non-zero velocity and volume

## Known issues
- Error handling is basic at best. Error messages might not immediately tell the problem and can require to be dug into the code
- Instrument volume processing ADSR modelling option: The loop value of a VRC6 instrument is not detected if the loop is not starting at the beginning of the volume sequence
