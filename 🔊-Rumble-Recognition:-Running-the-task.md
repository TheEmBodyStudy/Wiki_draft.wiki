# In preparation for the experimental session
Your participant should arrive to the testing session having fasted for the past 3 hours. 

# Preparing to run the task
### Before the participant arrives

Prepare stethoscope
> Plug the USB adaptor into the computer. *_Make sure the stethoscope is plugged in before launching PsychoPy_*. Plug the audio cable into the stethoscope. Check the stethoscope is plugged in and switched on (to switch on, hold down the top right and bottom left buttons simultaneously). Check the filter settings (the top 3 dots should be in positions 2 and 3). Check the volume settings on the stethoscope (the volume on the stethoscope should be set to 0). *_Make sure the stethoscope is plugged in before launching PsychoPy_*

Prepare task computer and PsychoPy
> Switch on the computer. Turn computer volume up to 100%. Launch PsychoPy. Close the Builder and Coder windows. In the Runner window, press the blue cross to load the task file 'embody_start.py'. 

> Have the sparkling water, measuring jug and drinking cup ready.

### When the participant has arrived

Attach psychophysiology recording equipment
> Position and attach the stethoscope on the left upper quadrant of the participants torso. If applicable, attach ECG and/or EGG electrodes and breathing belts. 

Prepare/Adjust the participants seated position
> Make sure the chair is reclined (~45 degrees). Check the participant is sitting in a position where they can reach the mouse without having to move. 

Psychophysiology recording
> Start recording and check quality of signals. Check the stethoscope is recording sounds.

***

# Running the task 
Select the task from the Em-Body start menu.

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

> When the participant is entering their subjective responses at the end of Block 2, prepare the sparkling water: Measure and pour 200ml of sparkling water into the mug. Hand to the participant at the start of the 45 second countdown. Repeat at the end of Block 3.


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

The file should look like this: 

```
Participant ID	###
Trial	Participant_Sound_Loc	Button	Response_code	Confidence
Training	1	Sound 2	2	66
Question	Hunger1	30	NA	NA
Question	Thirst1 	60	NA	NA
Question	Nausea1	0	NA	NA
Question	Disgust1 	0	NA	NA
0	1	Sound 2	2	91
1	1	Sound 1	1	66
2	2	Sound 2	2	100
3	1	Sound 1	1	60
...
Question	Hunger2	39	NA	NA
Question	Thirst2 	56	NA	NA
Question	Nausea2	0	NA	NA
Question	Disgust2 	0	NA	NA
8	2	Sound 2	2	28
9	2	Sound 1	1	49
10	2	Sound 2	2	48
11	1	Sound 2	2	65
12	1	Sound 2	2	13
...
Question	Hunger3	59	NA	NA
Question	Thirst3 	58	NA	NA
Question	Nausea3	1	NA	NA
Question	Disgust3 	0	NA	NA
16	1	Sound 1	1	60
17	1	Sound 2	2	86
18	1	Sound 1	1	70
...
Question	Hunger4	57	NA	NA
Question	Thirst4 	14	NA	NA
Question	Nausea4	2	NA	NA
Question	Disgust4 	2	NA	NA
24	1	Sound 1	1	98
25	1	Sound 2	2	54
26	2	Sound 2	2	68
...
Question	Hunger5	60	NA	NA
Question	Thirst5 	7	NA	NA
Question	Nausea5	0	NA	NA
Question	Disgust5 	0	NA	NA
Question	TaskGeneral	50	NA	NA
Question	Difficulty	67	NA	NA
Question	Gut_Norm 	82	NA	NA
Question	Drink_Like 	51	NA	NA

```


***
[Return to Rumble Recognition](https://github.com/TheEmBodyStudy/Wiki_draft/wiki/%F0%9F%94%8A-Rumble-Recognition)