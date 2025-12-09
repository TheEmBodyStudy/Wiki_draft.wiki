# Preparing to run the task
This task requires a specific set up in Spike - the code that plays the tones relative to the detected R-peak. After you have loaded the appropriate configuration file, *_do not open a new data file_*. Rather, load and run the Spike code `Cardiac_tones_0104`. Use the `Start Sample` to begin recording. Adjust the threshold for peak detection such that the R-peak is discriminated, and there is a single trigger per peak. It should look something like this: [ADD PICTURE].

***
# Running the task 
Choose Heartbeat Discrimination Task with and without Breath Hold from menu.

Read the instructions on the screen. Make sure you have control of the keyboard, and are clicking through yourself (i.e. do not let the participant press enter).

### Instructions:
In this task, the computer will play your heartbeat back to you in real time. Whenever the computer detects a beat, it will play a tone. It either plays the tone at the same time as your heartbeat, or it delays playing the tone, so that the tone is in between your heartbeats. Your task is to find out whether the eight beeps you hear are at the same time as your heartbeat or not.

> *_Press ENTER go to next instruction page._*

You will first see the heart on the screen which means the beeps are about to start. If you'd like to close your eyes, you can use the heart as a sign to do that. Once the beeps have finished, please tell me whether you think the beeps were in-sync or out-of-sync with your heartbeat. Then, please tell me how confident you are in your decision on a scale from 0 (total guess) to 100 (certain). Sometimes you will be asked to hold your breath while the beeps are playing. You will see the words “INHALE, HOLD YOUR BREATH”, on the screen as your sign to inhale. Please take a deep breath and hold it while the beeps are playing. You can return to breathing normally once the beeps stop. If you do not need to hold your breath, you’ll see and hear “BREATHE NORMALLY”. 

> *_Press ENTER go to next instruction page._*

The whole task takes about 30 minutes and you will be offered short breaks throughout. We will now do a couple of practice trials, so you can hear some beeps, try the breath hold, and practice how to respond.

> *_Press ENTER to start the training._*

It is very important that you stay as still as possible during the task, especially when the beeps are playing. If there is too much movement, the task won’t work and we may have to restart. We will have a couple of breaks throughout where you can shuffle and get comfortable if necessary, but, again, please stay as still as possible for the rest of the time. Remember, if you don’t know the answer, just give it your best guess. Do you have any questions before we begin? 

> *_Press ENTER to start the task._* 

> *_After the eight beeps have played, ask the participant for their response_* 

Do you think the beeps were in-sync or out-of-sync with your heartbeat? 
> *_Click on the button._*

And how confident are you from 0 to 100? 
> *_Enter their response._*  

***
# Output
The task generates a structured TSV file (`sub-###_hdt_breath_hold.tsv`) containing:
- Participant ID
- Date (YYYY-MM-DD)
- Time (HH:MM:SS)
- Condition (training / breath hold/ no breath hold)
- Trial
- Delay	
- Button	
- Response_code	(1 = in-sync, 0 = out-of-sync)
- Confidence

It will be saved in the `beh` directory:
```
Raw_data/
  └── sub-###/
      └── ses-##/
          ├── beh/
          │   └── sub-###__hdt_breath_hold.tsv
          ├── physio/
          └── logs/
```

The file should look like this: 

```
Participant ID	124
Date	2025-11-17
Time	15:06:27
Condition	Trial	Delay	Button	Response_code	Confidence
Training	1	500	out-of-sync	0	85
Training	2	250	in-sync	1	100
no breathhold	1	500	in-sync	1	65
no breathhold	2	250	in-sync	1	90
no breathhold	3	250	in-sync	1	90
no breathhold	4	250	in-sync	1	50
no breathhold	5	500	out-of-sync	0	40
breathhold	6	250	in-sync	1	80
breathhold	7	250	in-sync	1	100
breathhold	8	500	out-of-sync	0	90
breathhold	9	500	out-of-sync	0	90
breathhold	10	500	out-of-sync	0	100
no breathhold	11	250	in-sync	1	100
no breathhold	12	250	out-of-sync	0	45
no breathhold	13	500	in-sync	1	70
...
Post_task_question	TaskGeneral	24	NA	NA	NA
Post_task_question	Difficulty	55	NA	NA	NA
Post_task_question	Breathless	60	NA	NA	NA
```

***
[Return to Heartbeat Discrimination Task with and without Breath Hold](https://github.com/TheEmBodyStudy/Wiki_draft/wiki/%E2%9D%A4%EF%B8%8F--Heartbeat-Discrimination-Task-with-and-without-Breath-Hold)
