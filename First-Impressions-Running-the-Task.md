### Instructions: 
*_Training_*

You will do the next task at the same time as another participant who is in another testing room, so let me just check that they are ready as well. 
>Check phone/leave the room. 

Okay they are nearly ready, so let’s set up the task.

This task explores the quick judgements we make about others when we first meet them, especially in technology-based interactions like video calls. This will be done with another participant who is here today in a separate testing room. In this task, you will either judge the other participant or be judged. After completing training in both roles, the computer will randomly decide which role you will do today. 
First, we will train you how to:
-	Make judgements: in which you answer questions about the other participant
-	Be judged: in which you respond while the other participant forms their impressions

Once training is completed, the computer will determine your role, and we will proceed with the task. 

> Press ENTER go to next instruction page.

First, let’s practice how you would answer questions about the other person. This is a training so you will see a video of a past participant, but the screen layout and how to respond is what it will really look like. In the real task, you would see a livestream of the other participant and statements that you should answer about them. Make your rating by moving the mouse from left to right along the line from ‘Not at all’ to ‘Definitely’. Click the left mouse button to lock in your rating and the dot will turn green. You have about 7 seconds to make each response before it moves on to the next question.
 
> Press ENTER go to next instruction page.

When the time is up, you will be asked to indicate how you felt while rating the other person on a grid. This is the same grid as the previous video task where you have to say how excited or calm, and how unpleasant or pleasant you felt, and how much you felt that way using the scale 
The grid has two sides: top to bottom shows how much energy you feel, where the top is more energized or active and the bottom is more tired or calm. From left to right is how unpleasant or pleasant you feel: left means more unpleasant or uncomfortable, and right means more pleasant or comfortable.
First use the mouse to position the dot on the grid and then click the left mouse button to lock it in place. You can then adjust the size of the dot. This size indicates how strongly you feel that way: a big dot means you felt overwhelmed by that emotion, and a small dot means it was less intense. Move the mouse along the slider to adjust the size and click again to lock it in. 
We are interested in how different people feel in these social conditions, so please be honest if you felt very strongly or perhaps you didn't feel much - that's completely ok! 


Do you have any questions? Let’s practice the rater role 
> Press Enter to start practice for rater.


Now let’s practice what to do if the other person is answering questions about you. In the real task, they would see a live stream of you on their screen and make ratings on statements like the ones you just saw. All you need to do is sit still and look directly at the cross on the screen. Occasionally, you will be asked to say how bored, and how anxious you feel. Answer this using the same type of sliding scale as before within 5 seconds. If you get rated, we will also keep a recording of the livestreamed video so that we can review it later if we need to.
When the other person has finished answering all the questions, the grid will appear, and you should move the dot to how you felt while being rated and how strongly. 

At the end of the practice, you will be randomly assigned your role, rated or rater. Are you ready to begin this practice? 
> Press Enter to start practice for rated.

> If you notice the participant looking around, remind them that they should be looking at the fixation cross. 


*Task*
> Say that the other person is finishing the practice, and we are just waiting for them to be rated. 

So, you are going to be the person being rated. As a reminder: the other person will be viewing the live stream of you on their screen and making ratings. Please sit still and look directly at the cross on the screen. When you see a question on the screen, please answer quickly using the sliding scale. We will also keep a recording of the livestreamed video. The task will begin as soon as the countdown finishes. 

# Output

he task generates a structured TSV file (sub-###_hdt_breath_hold.tsv) containing:

Participant ID
Date (YYYY-MM-DD)
Time (HH:MM:SS)
QuestionIndex (Question number during RATING)
QuestionText	
Rating	
Condition (Task Condition)
X (Affect Grid Coordinate)
Y (Affect Grid Coordinate)
Intensity
Free Text

It will be saved in the beh directory:
```
Raw_data/
  └── sub-###/
      └── ses-##/
          ├── beh/
          │   └── sub-###_social_evaluation.tsv
          ├── physio/
          └── logs/
```

The file should look like this:

```
Participant ID	###
QuestionIndex	QuestionText	Rating	Condition	X	Y	Intensity	FreeText
1	looks tense	68	RATE_Training	NA	NA	NA	"[""Not at all"", ""Definitely""]"
2	seems uncomfortable being recorded	50	RATE_Training	NA	NA	NA	"[""Not at all"", ""Definitely""]"
3	is blushing	22	RATE_Training	NA	NA	NA	"[""Not at all"", ""Definitely""]"

Affect_Grid	Affect_Grid_RATE	NA	RATE_Training	49.0	15.0	36	NA

Bored_0	Affect_Rating_RATED	8	RATED_Training	NA	NA	NA	['Very bored', 'Very engaged']
Anxiety_0	Affect_Rating_RATED	99	RATED_Training	NA	NA	NA	['Very anxious', 'Very relaxed']
Affect_Grid	Affect_Grid_RATED	NA	RATED_Training	50.0	49.0	7	NA

Bored_1	Affect_Rating_RATED	28	RATED_Task	NA	NA	NA	['Very bored', 'Very engaged']
Anxiety_1	Affect_Rating_RATED	97	RATED_Task	NA	NA	NA	['Very anxious', 'Very relaxed']
Bored_2	Affect_Rating_RATED	0	RATED_Task	NA	NA	NA	['Very bored', 'Very engaged']
Anxiety_2	Affect_Rating_RATED	99	RATED_Task	NA	NA	NA	['Very anxious', 'Very relaxed']
Bored_3	Affect_Rating_RATED	0	RATED_Task	NA	NA	NA	['Very bored', 'Very engaged']
Anxiety_3	Affect_Rating_RATED	100	RATED_Task	NA	NA	NA	['Very anxious', 'Very relaxed']

Affect_Grid	Affect_Grid_RATED	NA	RATED_Task	19.0	2.0	20	NA

Words	Words_RATED	NA	RATED_Task	NA	NA	NA	bored
Words	Words_RATED	NA	RATED_Task	NA	NA	NA	nothing much
```

***
[Return to First Impressions](https://github.com/TheEmBodyStudy/Wiki_draft/wiki/First-Impressions)