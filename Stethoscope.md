***
## 🖥️ Tasks with Stethoscope
> <img width="20" height="20" alt="image" src="https://github.com/user-attachments/assets/fb7254e8-d40c-44c4-9861-adf82c644ebb" /> [Rumble Recognition](https://github.com/Hannah-Savage/Wiki_draft/wiki/%F0%9F%94%8A-Rumble-Recognition)
***

## 🛠️ Preprocessing Pipeline

The preprocessing pipeline: 
1. Applies 50 Hz notch filter to remove mains interference
2. Applies a bandpass filter (100-500 Hz)
3. Mean centres the signal (removes the mean from signal)

### Inputs/Parameters 
* `[TASK]_stethoscope_clean_plot(trimmed_unprocessed_file_name, output_yaml_path, save_dir, participant_id, low_memory=False)`

```
Where: 
    trimmed_unprocessed_file_name : str
        Path to the TSV file containing raw stethoscope data
    output_yaml_path : str
        Path to the YAML configuration file containing sampling rate settings
    save_dir : str
        Directory where output plots will be saved
    participant_id : str
        Unique identifier for the participant
    low_memory : bool, optional
        Whether to use low memory mode when reading CSV, default is False
```

### Outputs
* `[stetho_amplitude_clean]` vector of clean signal that gets appended to the sub-###_[TASK]_trimmed_preprocessed

* `sub-###_[TASK]_stethoscope.png`