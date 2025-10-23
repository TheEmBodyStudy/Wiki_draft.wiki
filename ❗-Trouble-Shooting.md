## 🔊 [Rumble Recognition](https://github.com/Hannah-Savage/Wiki_draft/wiki/%F0%9F%94%8A-Rumble-Recognition)
### ❗ Static noise
Solution 1: Unplug and re-plug in the audio cable to both the stethoscope device and the audio adaptor.

Solution 2: If the noise sounds “static”, make sure the audio gain control (ACG) is switched off in the sound device manager. 
* Control Panel > Hardware and Sound > Sound > Stethoscope
* Double click on Stethoscope

### ❗ Calibration countdown gets 'stuck'
If the countdown does not start when you start the calibration (i.e. is “stuck” on 30), then the stethoscope likely hasn’t been plugged in correctly before you launched PyschoPy.

Solution: Close PsychoPy completely, unplug the stethoscope, plug it back in, launch PsychoPy again, set up the correct folder, and launch the Start Menu (embody_start). 

### ❗ PsychoPy can't find the stethoscope device
Within PsychoPy run:

`devices = sd.query_devices()`
`print(devices)`
