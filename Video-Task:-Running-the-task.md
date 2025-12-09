### Instructions: 

In this task you will be watching different sets of videos. These videos contain content such as sharks, insects, deer and other animals, people being shot, people fighting and some injuries etc. While you’re watching them, you might feel various emotions – for example, irritation, engagement, or happiness. We are interested in how different people react to these different videos. Before each set of videos starts, you will see an instruction on the screen; either 'Watch', 'Immerse', or 'Distance'.


When you are told to 'Watch' - that's all you need to do, just sit and watch the video. When you are told to 'Immerse', please watch the videos and try to imagine yourself, a loved one, or a close friend in the situation shown. Try to fully engage with what you see in the scene. Maybe you can relate the video to something that has happened to you, or someone you know before. When you are told to 'Distance', we would like you to practice a mental strategy called self-distancing. Self-distancing is the ability to take mental ‘step back’ from your immediate reactions to events, and view these events from a broader, calmer, and less emotional perspective. One way of practicing this is to imagine yourself as an external observer, watching yourself watch the videos from a distance. Whenever you feel any emotion, even if it feels minor, try to distance yourself from your immediate reaction, by taking a step back from how you are feeling.


After watching the videos, you will first be asked to indicate how you feel on a grid. The grid has two sides: top to bottom shows how much energy you feel, where the top is more energized or active and the bottom is more tired or calm. From left to right is how unpleasant or pleasant you feel: left means more unpleasant or uncomfortable, and right means more pleasant or comfortable. First use the mouse to position the dot on the grid and then click the left mouse button to lock it in place. You can then adjust the size of the dot. This size indicates how strongly you feel that way: a big dot means you felt overwhelmed by that emotion, and a small dot means it was less intense. Move the mouse along the slider to adjust the size and click again to lock it in. We are interested in how different people react to these different videos, so please be honest if you felt very strongly or perhaps you didn't feel much - that's completely ok!


You will then be asked to tell us how the videos made you feel. When the question appears, type a feeling and press enter to save. If you want to enter a second feeling, you can type another and press enter. Keep going until you have entered all the feelings you experienced, or reached the maximum of 5.
Finally, we will ask you to report how well you think you managed to view the videos according to the instruction given to you. We understand that it might be tricky to do the Immerse and Distance instructions, or you might do those when you shouldn't and that is completely fine! Simply honestly report how well you think you managed on this sliding scale. Use the mouse to move the dot between Immerse, Watch and Distance and click the left button to lock it in, and then try to follow the instructions again next time.


Before starting the next set of videos, you will see an instruction to relax before the next instruction ('Watch', 'Immerse', or 'Distance') is shown on screen. Please take a moment then to relax and prepare for the next set of videos.


We will now have a short quiz to make sure you understand the task. Click on the option you think is correct.

> Press ENTER to start the quiz

> If the participant gets any of the answers wrong, explain the instructions again. 


We will now go through a training block to familiarize yourself with the task and the type of videos. The rest of the task will contain similar videos so these examples are intended to give you an idea of what to expect. If you feel comfortable with the videos presented here, we can proceed with the task.

> Place the keyboard in front of the participant. Press ENTER to start the training.


That's the training finished. Are you happy to begin the main task?

*If participant says yes*

Great - Do you have any questions before we start?
> Press ENTER to start the task.

*If participant says no*

That's no problem. We can just skip this! 

***
# Output
The task generates a structured TSV file (`sub-###_hdt_breath_hold.tsv`) containing:
- Participant ID
- Experiment Version
- Negative Video Set Order
- Task (Training/ WATCH/ IMMERSE/ DISTANCE)
- Condition (Training_Negative, Training_Neutral, Neutral, Negative)
- Valence
- Arousal
- Intensity	
- Engagement
- Labels
- Video Files

It will be saved in the `beh` directory:
```
Raw_data/
  └── sub-###/
      └── ses-##/
          ├── beh/
          │   └── sub-###_emotion.tsv
          ├── physio/
          └── logs/
```

The file should look like this: 

```
Participant ID	###
Experiment Version	B
Negative Video Set Order	A
Task	Condition	Valence	Arousal	Intensity	Engagement	Labels	Video_files
Training	Training_Negative	0.0	99.0	100	81	['shocked', 'worried']	['OpenLAV_final/VID_709.mp4']
Training	Training_Neutral_1	50.0	16.0	50	50	['peaceful']	['DEVO_final/102.5.mp4']
Training	Training_Neutral_2	50.0	30.0	66	0	['calm']	['OpenLAV_final/VID_1017.mp4']
WATCH	Neutral	73.0	12.0	50	50	['calm', 'relaxed']	['Neutral_4.mp4']
WATCH	Negative	2.0	26.0	73	0	['disgusted', 'worried', 'upset']	['Negative_SD_1.mp4']
DISTANCE	Neutral	50.0	50.0	23	50	['dull']	['Neutral_6.mp4']
DISTANCE	Negative	32.0	6.0	29	100	['unpleasant']	['Negative_SD_3.mp4']
IMMERSE	Neutral	78.0	50.0	50	0	['elated', 'content']	['Neutral_3.mp4']
IMMERSE	Negative	49.0	50.0	12	2	['dull']	['Negative_SD_2.mp4']
WATCH	Neutral	76.0	48.0	66	50	['soothing', 'relaxed', 'chill', 'nostalgic']	['Neutral_2.mp4']
WATCH	Negative	40.0	80.0	28	51	['frightened']	['Negative_FA_1.mp4']
DISTANCE	Neutral	50.0	50.0	3	94	['dull']	['Neutral_5.mp4']
DISTANCE	Negative	14.0	64.0	12	100	['worried']	['Negative_FA_3.mp4']
IMMERSE	Neutral	50.0	18.0	50	0	['bored']	['Neutral_1.mp4']
IMMERSE	Negative	0.0	97.0	99	0	['scared', 'disgusted']	['Negative_FA_2.mp4']
Question	ExpressionComfort	70
Question	ExpressionConfidence	71
Question	BreathingControl	28

```

***
[Return to Video Task](https://github.com/TheEmBodyStudy/Wiki_draft/wiki/Video-Task)