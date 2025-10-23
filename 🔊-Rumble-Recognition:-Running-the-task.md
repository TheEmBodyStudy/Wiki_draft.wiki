### In preparation for the experimental session
Your participant should arrive to the testing session having fasted for the past 3 hours. 

# Preparing to run the task
*_Before the participant arrives_*

Prepare stethoscope
> Plug the USB adaptor into the computer. *_Make sure the stethoscope is plugged in before launching PsychoPy_*. Plug the audio cable into the stethoscope. Check the stethoscope is plugged in and switched on (to switch on, hold down the top right and bottom left buttons simultaneously). Check the filter settings (the top 3 dots should be in positions 2 and 3). Check the volume settings on the stethoscope (the volume on the stethoscope should be set to 0). *_Make sure the stethoscope is plugged in before launching PsychoPy_*

Prepare task computer and PsychoPy
> Switch on the computer. Turn computer volume up to 100%. Launch PsychoPy. Close the Builder and Coder windows. In the Runner window, press the blue cross to load the task file 'gastric_stethoscope_self_task.py'. 

> NOTE: *_This task is coded to be integrated into the Em-Body toolkit where saving and Participant ID labelling is automatic (to be released soon - stay tuned!). Prior to this release, the task uploaded here will run as a stand alone, but you will need to set the participant ID and directory to save your files in manually. To do this, go to LINE 377 of  gastric_stethoscope_self_task.py and edit the 'Participant ID' in the 'data_to_write' dictionary, as well as the 'directory' variable._*

Prepare the drinks:
> Prepare the sparkling water: Measure and pour 200ml of sparkling water into mug 1. 

> Prepare the high protein meal replacement shake ([Black Edition Unflavoured Unsweetened Huel](https://uk.huel.com/products/huel-black-edition?variantId=2515003d-8d12-4d63-9de7-75c5da524487)): Pour 200ml of water into the shaker. Add one scoop of powder to the shaker. Shake for 2 minutes until smooth. Pour 200ml of high protein meal replacement shake into mug 2.

*_When the participant has arrived_*

Attach psychophysiology recording equipment
> Position and attach the stethoscope on the left upper quadrant of the participants torso. If applicable, attach ECG and/or EGG electrodes and breathing belts. 

Prepare/Adjust the participants seated position
> Make sure the chair is reclined (~45 degrees). Check the participant is sitting in a position where they can reach the mouse without having to move. 

Psychophysiology recording
> Start recording and check quality of signals. Check the stethoscope is recording sounds.

***

# Running the task 
Select the task from the PsychoPy Runner window and press PLAY.

Read the instructions on the screen. Make sure you have control of the keyboard, and are clicking through yourself (i.e. do not let the participant press enter).
### Instructions: 
> In this task we are interested to know how well people can detect sensations from their stomach. You will hear two sounds - in one of them we will play your stomach sounds to you live, and in the other we will play pre-recorded sounds from your stomach.  Your task is to figure out which of the sounds, sound 1 or 2, is live.

> *_Press ENTER go to next instruction page._*

> You will see an icon of a stomach on the screen as your signal that the sounds are about to begin. Once they have finished, you will be asked to submit your answer by clicking the button using the mouse on sound 1 or sound 2. Then, you need to indicate how confident you are in your decision using a sliding scale from Guess to Certain.
 
> *_Press ENTER go to next instruction page._*

> You will do this 10 times, then you will drink Drink1 (fizzy water) and do this another 10 times, then you drink Drink 2 (Huel) and do this a final 10 times. The whole task takes about 30 minutes. Throughout the task, there will be some questions and you answer them using the same type of sliding scale as before.(The following instructions are not on screen, so please read them out) Now we need to do a short 30 second calibration. Please stay as still and quiet as possible during this time.

> *_Make sure you and the participant are both sat still and not about to talk. Press ENTER to start Calibration._*

> Well done. Now we will do a practice trial. It’s really important you stay quiet and still throughout, even when making your responses, but this is your chance to ask any questions before we begin the real thing. 

> *_Press ENTER to start the training._*

***

> We will start the real task now. You will do this 10 times now, so remember to stay quiet and still throughout, even when making your responses, and if you need to shuffle or ask a question, please wait until you are told to take the first drink.

> *_Press ENTER to start the task._*

Progress through the task, as directed on the screen. 

# Output
The task generates a structured TSV file (`sub-###_rumble_recognition.tsv`) containing:
- Participant ID
- Date (YYYY-MM-DD)
- Time (HH:MM:SS)
- Trial	
- Participant_Sound_Loc	(which sound was the live sound)
- Button (which button was selected)
- Response_code	(button re-coded to 1 or 2)
- Confidence

It will be saved in the `beh` directory:
```
Raw_data/
  └── sub-###/
      └── ses-##/
          ├── beh/
          │   └── sub-###_rumble_recognition.tsv
          ├── physio/
          └── logs/
```
