***
## 🖥️ Tasks with FinoPress
> 🧍 [Active Stand](https://github.com/Hannah-Savage/Wiki_draft/wiki/%F0%9F%A7%8D-Active-Stand)

> 🎥 [Emotion Task](https://github.com/TheEmBodyStudy/Wiki_draft/wiki/Video-Task)

> 👩 [First Impressions](https://github.com/TheEmBodyStudy/Wiki_draft/wiki/First-Impressions)

***

## 🛠️ Preprocessing Pipeline
We use a median filter to smooth the data (from scipy.signal import medfilt) with kernal size 499.

### Inputs/Parameters 
* `[TASK]_fino_clean_plot(trimmed_unprocessed_file_name, output_yaml_path, save_dir, participant_id)`

```
Where: 
    trimmed_unprocessed_file_name : str, optional
        Path to the TSV file containing ECG data with 'ECG_amplitude' column.
    output_yaml_path : str, optional
        Path to the YAML configuration file containing sampling rate settings.
    save_dir : str, optional
        Directory where output plots will be saved.
    participant_id : str, optional
        Identifier for the participant, used in plot titles and filenames.
```

### Outputs
* `[signals_raw_cleaned['fiSYS']]` vector of clean signal (Systolic Blood Pressure) that gets appended to the sub-###_[TASK]_trimmed_preprocessed

* `[signals_raw_cleaned['fiDIA']]` vector of clean signal (Diastolic Blood Pressure) that gets appended to the sub-###_[TASK]_trimmed_preprocessed

* `sub-###_[TASK]_finoBP.png`