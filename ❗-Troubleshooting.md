-------

###  For general troubleshooting questions see [this page](https://github.com/TheEmBodyStudy/Wiki_draft/wiki/Getting-Started#general-troubleshooting)!

-------

## 🔊 [Rumble Recognition](https://github.com/Hannah-Savage/Wiki_draft/wiki/%F0%9F%94%8A-Rumble-Recognition)
❗ **Static noise**

*_Solution 1:_* Unplug and re-plug in the audio cable to both the stethoscope device and the audio adaptor.

*_Solution 2:_* If the noise sounds “static”, make sure the audio gain control (ACG) is switched off in the sound device manager. 
* Control Panel > Hardware and Sound > Sound > Stethoscope
* Double click on Stethoscope

❗**Calibration countdown gets 'stuck'**

If the countdown does not start when you start the calibration (i.e. is “stuck” on 30), then the stethoscope likely hasn’t been plugged in correctly before you launched PyschoPy.

*_Solution:_* Close PsychoPy completely, unplug the stethoscope, plug it back in, launch PsychoPy again, set up the correct folder, and launch the Start Menu (embody_start). 

❗**PsychoPy can't find the stethoscope device**

*_Solution:_* Within PsychoPy run:
```
devices = sd.query_devices()
print(devices)
```

***
## ❤️ [Heartbeat Discrimination Task with and without Breath Hold](https://github.com/Hannah-Savage/Wiki_draft/wiki/%E2%9D%A4%EF%B8%8F--Heartbeat-Discrimination-Task-with-and-without-Breath-Hold)
❗ The beeps aren't playing

*_Solution 1:_* You did not start collecting data using the Cardiac_tones_0104 script. 
To run this task, you must load a configuration file, but then *run a script* to start data collection. Step-by-step instructions:
1.	On the Spike laptop, load the configuration file
2.	Run task code (“Cardiac_tones_0104”)
3.	Click “Ok” when the messages pop up
4.	Press “Sample Start” 
5.	Check the ECG trace
6.	On the bottom trace (labelled “ECG”), right click, then hover over “channel 1”, then click “optimize Y range”
7.	Move the horizontal bar as needed such that just the peaks are crossing the line. You should see a black | in the markers channel.

*_Solution 2:_* The 1401 is not connected to speakers. 
In this task the CED equipment produces the tones. Therefore you need to have a BNC to audio adaptor that goes from the output port of your 1401, and is connected to speakers (we use desktop speakers). Make sure that this is connected correctly. 


***
## 🫁 [Respiratory Resistance Sensitivity Task (RRST)](https://github.com/embodied-computation-group/RespiroceptionMethodsPaper)
❗ Serial port initialization failed

This means the computer cannot communicate with the respiration device.

*_Solution 1:_*  Check that the device is powered ON. 

*_Solution 2:_* Check the USB between the computer and the device is plugged in. 
 
***
## 🫁 [Affective Respiratory Task (ART)](https://github.com/Hannah-Savage/Wiki_draft/wiki/%F0%9F%AB%81-Affective-Respiratory-Task-(ART))
❗ Serial port initialization failed

This means the computer cannot communicate with the respiration device.

*_Solution 1:_*  Check that the device is powered ON. 

*_Solution 2:_* Check the USB between the computer and the device is plugged in. 
 

***
## 🧍 [Active Stand](https://github.com/Hannah-Savage/Wiki_draft/wiki/%F0%9F%A7%8D-Active-Stand)
***
## 🎥 [Emotion Task](https://github.com/TheEmBodyStudy/Wiki_draft/wiki/Video-Task)
❗ **Videos do not play**

*_Solution:_* Check that the full set of videos have been downloaded and placed into a folder: `.\tasks_helpers\videos\...`. The file names should match names specified from line 211 in `emotion_task.py`. 

<img width="377" height="436" alt="image" src="https://github.com/user-attachments/assets/7da9343d-a119-486e-a20e-62ee1e21532d" />

***
## 👩 [First Impressions](https://github.com/TheEmBodyStudy/Wiki_draft/wiki/First-Impressions)
❗ **Video does not play**
*_Solution:_* Check that the videos has been downloaded and placed into the folder: `.\tasks_helpers\...`. The file names should match names specified from line 170 in `social_evaluation_task.py`. 

*_Solution:_* You may be using the wrong version of PsychoPy which does not cooperate with MovieStim3. Check that you have pip installed Pyschopy~=2023.1.3


***
## SOFTWARE ARCHITECTURE:
The following software architecture maps might help you to locate the source of your problem:

### Run tasks:
<img width="955" height="1592" alt="image" src="https://github.com/user-attachments/assets/7e1e7dd4-a859-4206-b400-31755e54ba45" />