***
## 🖥️ Tasks with Breathing Belts
> <img width="20" height="20" alt="image" src="https://github.com/user-attachments/assets/fb7254e8-d40c-44c4-9861-adf82c644ebb" /> [Rumble Recognition](https://github.com/Hannah-Savage/Wiki_draft/wiki/%F0%9F%94%8A-Rumble-Recognition)
 
> 🫁 [Respiratory Resistance Sensitivity Task (RRST)](https://github.com/embodied-computation-group/RespiroceptionMethodsPaper)

> 🫁 [Affective Respiratory Task (ART)](https://github.com/Hannah-Savage/Wiki_draft/wiki/%F0%9F%AB%81-Affective-Respiratory-Task-(ART))

> 🧍 [Active Stand](https://github.com/Hannah-Savage/Wiki_draft/wiki/%F0%9F%A7%8D-Active-Stand)

> 🎥 [Emotion Task](https://github.com/TheEmBodyStudy/Wiki_draft/wiki/Video-Task)

> 👩 [First Impressions](https://github.com/TheEmBodyStudy/Wiki_draft/wiki/First-Impressions)

***

## 🛠️ Preprocessing Pipeline

We use [rsp_clean](https://neuropsychology.github.io/NeuroKit/functions/rsp.html#rsp-clean) from [Neurokit2.](https://neuropsychology.github.io/NeuroKit/introduction.html)

We use the ['khodadad2018' method](https://doi.org/10.1088/1361-6579/aad7e6) which applies:

1. A Second order 0.05-3 Hz bandpass Butterworth filter. 

### Inputs/Parameters 
* `[TASK]_rsp_clean_plot(trimmed_unprocessed_file_name=None, output_yaml_path=None, participant_id=None, save_dir=None, breathing_belt=None, figsize_all_raw_cleaned=(35, 10), method='khodadad2018', method_rvt='harrison2021'):

```
Where: 
    trimmed_unprocessed_file_name : str
        Path to the TSV file containing the RSP data
    output_yaml_path : str
        Path to the YAML file containing configuration settings, including sampling rates
    participant_id : str
        Unique identifier for the participant
    save_dir : str
        Directory where the output plots will be saved
    breathing_belt : int
        Specifies which breathing belt data to process (1 or 2)
    method : str, optional
        Method to use for RSP signal processing (default: 'khodadad2018')
    method_rvt : str, optional
        Method to use for RVT processing (default: 'harrison2021')
```

### Outputs
* `['RSP_BB{breathing_belt}_Clean']` vector of clean signal that gets appended to the sub-###_[TASK]_trimmed_preprocessed.tsv

* `sub-###_[TASK]_RSP_BB{breathing_belt}.png` 
