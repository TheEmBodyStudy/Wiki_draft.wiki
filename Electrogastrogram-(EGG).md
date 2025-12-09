***
## 🖥️ Tasks with EGG
> <img width="20" height="20" alt="image" src="https://github.com/user-attachments/assets/fb7254e8-d40c-44c4-9861-adf82c644ebb" /> [Rumble Recognition](https://github.com/Hannah-Savage/Wiki_draft/wiki/%F0%9F%94%8A-Rumble-Recognition)
 
> ❤️ [Heartbeat Discrimination Task with and without Breath Hold](https://github.com/Hannah-Savage/Wiki_draft/wiki/%E2%9D%A4%EF%B8%8F--Heartbeat-Discrimination-Task-with-and-without-Breath-Hold)

> 🫁 [Respiratory Resistance Sensitivity Task (RRST)](https://github.com/embodied-computation-group/RespiroceptionMethodsPaper)

> 🫁 [Affective Respiratory Task (ART)](https://github.com/Hannah-Savage/Wiki_draft/wiki/%F0%9F%AB%81-Affective-Respiratory-Task-(ART))

> 🧍 [Active Stand](https://github.com/Hannah-Savage/Wiki_draft/wiki/%F0%9F%A7%8D-Active-Stand)

> 🎥 [Emotion Task](https://github.com/TheEmBodyStudy/Wiki_draft/wiki/Video-Task)

> 👩 [First Impressions](https://github.com/TheEmBodyStudy/Wiki_draft/wiki/First-Impressions)


***

## 🛠️ Preprocessing Pipeline

We use a pipeline written by [Edwin Dalmaijer](https://github.com/esdalmaijer). 

This pipeline: 
1. Centres EGG signal by subtracting mean
2. Rejects outliers using median absolute deviation (MAD) with 5.0 threshold
3. Applies Butterworth bandpass filter (0.5-10 cpm frequency range)
4. Applies movement filter to reduce motion artifacts around 3.0 cpm

### Inputs/Parameters 
* `[TASK]_ecg_clean_plot(trimmed_unprocessed_file_name, output_yaml_path, save_dir, participant_id)`

```
Where: 
    trimmed_unprocessed_file_name : str, optional
        Path to the TSV file containing ECG data with 'EGG_amplitude' column.
    output_yaml_path : str, optional
        Path to the YAML configuration file containing sampling rate settings.
    save_dir : str, optional
        Directory where output plots will be saved.
    participant_id : str, optional
        Identifier for the participant, used in plot titles and filenames.
```

### Outputs
* `[signals_raw_cleaned['EGG_Clean']]` vector of clean signal that gets appended to the sub-###_[TASK]_trimmed_preprocessed

* `sub-###_[TASK]_EGG.png` : This is a composite file of the following 

> `sub-###_[TASK]_EGG_whole_signal.png`

> `sub-###_[TASK]_EGG_movement_spectogram.png`

> `sub-###_[TASK]_EGG_power_signal.png`
