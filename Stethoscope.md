***
## 🖥️ Tasks with Stethoscope
> 🫁 [Respiratory Resistance Sensitivity Task (RRST)](https://github.com/embodied-computation-group/RespiroceptionMethodsPaper)

> 🫁 [Affective Respiratory Task (ART)](https://github.com/Hannah-Savage/Wiki_draft/wiki/%F0%9F%AB%81-Affective-Respiratory-Task-(ART))

***

## 🛠️ Preprocessing Pipeline

We use a median filter to smooth the data (from scipy.signal import medfilt) with kernal size 151.


### Inputs/Parameters 
* `respiration_rrst_spiro_clean_plot(trimmed_unprocessed_file_name=None,
                                      output_yaml_path=None,
                                      participant_id=None,
                                      save_dir=None,
                                      figsize_all_raw_cleaned=(35, 10),
                                      inhale1_offset_s=2,
                                      inhale2_offset_s=6)`

```
Where: 
    trimmed_unprocessed_file_name : str
        Path to the TSV file containing the SPIRO data.
    output_yaml_path : str
        Path to the YAML file containing configuration settings, including sampling rates.
    participant_id : str
        Unique identifier for the participant.
    save_dir : str
        Directory where the output plots will be saved.
    figsize_all_raw_cleaned : tuple, optional
        Figure size for the overall plot (default: (35, 10)).
    inhale1_offset_s : float, optional
        Offset (in seconds) for first inhale line after Trial start (default: 2s).
    inhale2_offset_s : float, optional
        Offset (in seconds) for second inhale line after Trial start (default: 6s).
```



* `respiration_art_spiro_clean_plot(trimmed_unprocessed_file_name=None,
                                     output_yaml_path=None,
                                     participant_id=None,
                                     save_dir=None,
                                     figsize_all_raw_cleaned=(35, 10))`

```
Where: 
    trimmed_unprocessed_file_name : str
        Path to the TSV file containing the SPIRO data.
    output_yaml_path : str
        Path to the YAML file containing configuration settings, including sampling rates.
    participant_id : str
        Unique identifier for the participant.
    save_dir : str
        Directory where the output plots will be saved.
    figsize_all_raw_cleaned : tuple, optional
        Figure size for the plot (default: (35, 10)).
```


### Outputs
* `df[spiro_clean]` vector of clean signal that gets appended to the sub-###_[TASK]_trimmed_preprocessed

* `sub-###_RESP_[TASK]_SPIRO.png` 