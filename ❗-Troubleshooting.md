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
***
## 🫁 [Respiratory Resistance Sensitivity Task (RRST)](https://github.com/embodied-computation-group/RespiroceptionMethodsPaper)
***
## 🫁 [Affective Respiratory Task (ART)](https://github.com/Hannah-Savage/Wiki_draft/wiki/%F0%9F%AB%81-Affective-Respiratory-Task-(ART))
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
## [Psychophysiology Files](https://github.com/TheEmBodyStudy/Wiki_draft/wiki/First-Impressions)
❗ **Extraction is empty**
*_Solution:_* This is most likely due to the numpy version you have installed being incompatible with the sonpy package used to read the Spike (CED) files. Uninstall your numpy and reinstall version numpy~=1.23.5.


***
## SOFTWARE ARCHITECTURE:
The following software architecture maps might help you to locate the source of your problem:

### Run tasks:
<img width="948" height="1332" alt="image" src="https://github.com/user-attachments/assets/c6004ef0-d8c4-49a9-8325-a572b6b53e9d" />

### Preprocess Data:
<img width="917" height="1751" alt="image" src="https://github.com/user-attachments/assets/9dc96b8a-b64c-4f77-bd5b-ce4e57531493" />