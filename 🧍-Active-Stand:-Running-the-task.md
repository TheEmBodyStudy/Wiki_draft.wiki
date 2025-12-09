# Running the task: 
Choose Active Stand Test from menu.

Read the instructions on the screen. Make sure you have control of the keyboard, and are clicking through yourself (i.e. do not let the participant press enter).


### Instructions: 
> In this task, we will ask you to lie down for 2 minutes, and then quickly stand up, and stand still for 3 minutes, without leaning against anything. Once we start, please stay as still and as quiet as possible. After the first 2 minutes, you will hear a 'beep', which means that you have 10 seconds to stand up as quickly as possible. We are interested in how different people feel during this task, so if you feel any symptoms, for example if you feel dizzy or lightheaded at any time, please let me know so I can make a note of this. As we need you to be as quiet as possible, please tell me with the fewest words possible. If you feel like you cannot continue the task because you feel unwell, please do sit down on the bed behind you. Please try to not fall asleep! Do you have any questions?

> *_Press ENTER go to next instruction page._*

> [Participant lays down.]

> *_Press ENTER to start the task._*

> [!IMPORTANT]
If the participant experiences any symptoms (e.g. dizzy, lightheaded), press the appropriate letter on the keyboard (e.g. D for dizzy, L for lightheaded, etc). If the symptom mentioned is not in the list, press SPACEBAR instead. 

> *_When you hear the “beep” (after 2 minutes):_* Please now stand up as quickly as possible, face the door, and do not hold on or lean against anything. Remember to tell me how you’re feeling.

> *_When you hear the “beep” (after 3 minutes): return participant to seated position at computer._* Now please answer these questions about how you felt when you stood up. 



# Output
The task generates a structured TSV file (`sub-###_active_stand.tsv`) containing:
- Participant ID
- Date (YYYY-MM-DD)
- Time (HH:MM:SS)
- Experiment Version
- Timing data:
  - Timepoint
  - Time (seconds)
  - Timepoint Label

It will be saved in the `beh` directory:
```
Raw_data/
  └── sub-###/
      └── ses-##/
          ├── beh/
          │   └── sub-###_active_stand.tsv
          ├── physio/
          └── logs/
```

The file should look like this: 

```
Participant ID	###
Experiment Version	1.0
Timepoint	Time (seconds)	Timepoint Label
0	1.0600000678095967e-05	Start of task - lying down
110	110.00656399999934	PhysioCal off
120	120.00647000000026	Start 10 second timer to stand
130	130.99028149999867	Start of standing phase
160	160.00748419999945	30 seconds
190	190.00800479999816	1 minute
195	195.0081026000007	PhysioCal on
220	220.00848209999822	1 minute 30 seconds
250	250.00909540000066	2 minutes
280	280.0096298999997	2 minutes 30 seconds
310	310.01015669999833	3 minutes
340	340.0107186999994	3 minutes 30 seconds
370	370.011332099999	End of experiment
Post_task_question	Lightheadedness	1
Post_task_question	Dizziness	0
Post_task_question	Faint	0
Post_task_question	Blackout	0
Post_task_question	VisionProblems	2
Post_task_question	HeadDiscomfort	0
Post_task_question	NeckDiscomfort	0
Post_task_question	Fatigue	1
Post_task_question	Weakness	1
Post_task_question	TroubleConcentrating	74
```


***
[Return to Active Stand](https://github.com/TheEmBodyStudy/Wiki_draft/wiki/%F0%9F%A7%8D-Active-Stand)