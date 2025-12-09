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



***
[Return to Active Stand](https://github.com/TheEmBodyStudy/Wiki_draft/wiki/%F0%9F%A7%8D-Active-Stand)