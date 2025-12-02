Our preprocessing pipeline visualises single subject behavioural data from the Em-Body Toolkit tasks.

### <img width="20" height="20" alt="image" src="https://github.com/user-attachments/assets/b00f38ed-7f30-4c3d-a9bf-c003602b84eb" /> `gastric_beh.py`

1. `gastric_plot_accuracy()`

Processes behavioural data to compute and visualise **average accuracy** for the "Fasted" (trials 1–16) and "Sparkling Water" (17–32) conditions.

- **Input:** `.tsv` file, save directory, participant ID.
- **Output:** A vertical strip plot showing accuracy (%) for the "Fasted" (trials 1–16) and "Sparkling Water" (17–32) conditions.
- **Error Handling:** Saves a fallback image with an error message if data is missing or invalid.

2. `gastric_plot_confidence()`

Processes behavioural data to compute and visualise **confidence ratings** for the "Fasted" (trials 1–16) and "Sparkling Water" (17–32) conditions.

- **Input:** `.tsv` file, save directory, participant ID.
- **Output:** A combined boxplot and stripplot showing confidence ratings (%) by condition ("Fasted" and "Sparkling Water") over trial blocks.
- **Error Handling:** Saves a fallback image if an error occurs during processing or plotting.

3. `gastric_plot_subjective`

Processes behavioural data to visualise participants' **subjective ratings** for different question types and instances during the task.

- **Input:** `.tsv` file, save directory, participant ID.
- **Output:** Multiple subplots (one per question type) showing button response values across instances, using jittered strip plots and green color gradients.
- **Error Handling:** Saves a fallback image if data is missing or invalid.

---
<div style="width: 100%; height: 10px; background-color: #F55247; margin: 10px 0;"></div>

### <img width="20" height="20" alt="image" src="https://github.com/user-attachments/assets/f400afe2-73b4-47d8-8a71-14f5fffedb62" /> `cardiac_beh.py`

1. `cardiac_plot_accuracy_and_responses()`

Processes behavioural data to compute and visualise **mean accuracy** and **response counts** for "no breathhold" and "breathhold" conditions.

- **Input:** `.tsv` file, save directory, participant ID.  
- **Output:** A figure with two plots:  
  - A stripplot showing mean accuracy (%) per condition.  
  - A stacked bar chart showing counts of "in-sync" vs "out-of-sync" responses by condition.  
- **Error Handling:** Saves a fallback image with an error message if data is missing or invalid.

2. `cardiac_plot_confidence()`

Processes behavioural data to visualise **confidence ratings** by condition.

- **Input:** `.tsv` file, save directory, participant ID.  
- **Output:** A two-panel figure:  
  - A black boxplot overlaid with colored strip plots showing confidence ratings (%) for each condition.  
  - A vertical KDE plot showing the distribution of confidence ratings by condition.  
- **Error Handling:** Saves a fallback image if processing or plotting fails.

3. `cardiac_plot_signal_detection_distributions()`

Analyzes behavioural data using Signal Detection Theory (SDT) metrics (d′ and c′) for each condition and visualises the underlying internal response distributions.

- **Input:** Behavioural TSV file, save directory, participant ID.  
- **Output:** Two side-by-side plots (one per condition) showing Gaussian noise and signal distributions, annotated with d′ and criterion (c′).  
- **Error Handling:** Saves a fallback image if data is missing or insufficient trials are present.

4. `cardiac_plot_subjective()`

Processes behavioral data to visualise participants' **subjective ratings** collected after the task.

- **Input:** `.tsv` file, save directory, participant ID.  
- **Output:** Multiple horizontal strip plots (one per question type) showing subjective button response values across instances.  
- **Error Handling:** Saves a fallback image if data is missing or invalid.

---
<div style="width: 100%; height: 10px; background-color: #F55247; margin: 10px 0;"></div>

### <img width="20" height="20" alt="image" src="https://github.com/user-attachments/assets/6dfe4a47-c112-44b8-9bc1-a3cf0b49b388" /> `active_stand_beh.py`

1. `active_stand_plot_subjective()`

Processes behavioural data from the **Active Stand Task** and visualises participants' **subjective ratings** across different question types collected after the task.

- **Input:** `.tsv` file, save directory, participant ID.  
- **Output:** Multiple vertical strip plots (one per question type) showing button response scores across instances, using a clean and modern layout.  
- **Error Handling:** Saves a fallback image if data is missing or invalid.

---
<div style="width: 100%; height: 10px; background-color: #F59242; margin: 10px 0;"></div>

### <img width="20" height="20" alt="image" src="https://github.com/user-attachments/assets/0c482926-0f09-44dd-91cc-cd9801f6e5d0" />`emotion_beh.py`

1. `emotion_plot_grid()`

Generates an affect grid (scatter plot grid) showing **Valence** vs **Arousal** ratings across conditions and tasks.

- **Input:** `.tsv` file, save directory, participant ID.  
- **Output:** A scatter plot with jittered points sized by intensity, coloured by condition (Neutral vs Negative), with quadrant labels (“Exciting”, “Calm”, etc.).  
- **Error Handling:** Saves a fallback image if data is missing or processing fails.

2. `emotion_plot_wordcloud()`

Creates a word cloud from reported emotion labels in the Video Task.

- **Input:** `.tsv` file, save directory, participant ID.  
- **Output:** A word cloud image visualising the frequency of emotion labels, styled with a white background and copper colormap.  
- **Error Handling:** Saves a fallback image if labels are missing or an error occurs.

3. `emotion_plot_engagement()`

Plots engagement ratings for tasks WATCH, IMMERSE, and DISTANCE by condition.

- **Input:** `.tsv` file, save directory, participant ID.  
- **Output:** Three stacked strip plots showing engagement scores (0–100) per task, colored by condition using the "Oranges" palette.  
- **Error Handling:** Saves fallback image if data is missing or plotting fails.

---
### <img width="20" height="20" alt="image" src="https://github.com/user-attachments/assets/33a1678b-9e3b-41d2-bff4-94d207260e6d" />`respiration_rrst_beh.py`

1. `respiration1_threshold_plot()`

Generates and saves a **threshold estimation plot** for the respiration task from two staircases.

- **Input:**  `.mat` behavioural data file, save directory, participant ID, figure size (optional).  
- **Output:** Plot of stimulus intensity (occlusion in mm) over trials by staircase. Correct and incorrect responses marked with different scatter styles. Threshold annotated as mean of last stimulus values from each staircase.
- **Error Handling:** Saves fallback image if data is missing or plotting fails.

2. `respiration1_confidence_plot()`

Plots **confidence ratings** by staircase for the respiration task.

- **Input:** `.mat` behavioural data file, save directory, participant ID, figure size (optional).  
- **Output:** Top panel: Black boxplot with colored scatter points showing confidence ratings (%) by staircase.  
  Bottom panel: Vertical KDE plots showing confidence rating distributions per staircase.  
- **Error Handling:** Saves fallback image if data is missing or plotting fails.

---
### <img width="20" height="20" alt="image" src="https://github.com/user-attachments/assets/56914215-df35-4527-93fa-84ff9722c0f3" /> `respiration_art_beh.py`

1. `respiration_art_plot_subjective()`

Generates a multi-panel subjective experience plot for the Affective Respiration Task (ART), visualizing participants’ ratings across multiple breathing-related dimensions as a function of occlusion intensity and breath duration.

- **Input:**  `Behavioral.mat` data file containing the resultsARTask structure; output save directory; participant ID; optional figure size.
- **Output:** A figure summarizing seven subjective respiratory experience ratings—difficulty, anxiety, dull/slow, jittery/shaky, effortful, relieved, and flat/numb. Each dimension is displayed as a boxplot with overlaid scatter/strip points, separated by occlusion intensity and color-coded by breath duration (short vs. long). 
- **Error Handling:** If data fields are missing, corrupt, or if plotting fails, the function automatically generates and saves a fallback error image and returns its path.

