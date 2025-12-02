### How to run and how it works: 
Simply click on the task and data types (channels) you would like to preprocess!

For each task - channel combination that you select to run, there is a function file with a function/s that are called to process the data.

Click on the data type (channel) in the right-hand menu bar for more information.

<img width="917" height="1751" alt="image" src="https://github.com/user-attachments/assets/975c7810-cacc-4bb7-b36f-f6fd23c2e7c8" />

## QC Report
Each time you run the preprocessing pipeline, you will generate a PDF that details: 
* date and time stamp of preprocessing run
* the files available for that participant
* the tasks and channels selected for preprocessing
* subject level plots of selected tasks and channel data for visual inspection of quality

It looks something like this: 

<img width="500" height="500" alt="image" src="https://github.com/user-attachments/assets/c33da565-5ace-4076-a44c-58756a705fe2" /> 
<img width="500" height="500" alt="image" src="https://github.com/user-attachments/assets/eec490c6-bf40-48d4-96b0-36c2e06c84b8" />


## Logging
Running the selected tasks and channels will generate log files within each subjects directory that look something like this: 

```
2025-11-24 12:00:01,150 - INFO - === Starting processing for participant: sub-001 ===
2025-11-24 12:00:01,151 - INFO - Subject-level log file: /data/derivatives/sub-001/preprocessing_log_sub-001_20251124_120000.log
2025-11-24 12:00:01,200 - INFO - Created folder for participant at: /data/derivatives/sub-001
2025-11-24 12:00:01,300 - INFO -  Running task: Rumble Recognition
2025-11-24 12:00:01,301 - INFO -  Channels for task Rumble Recognition: ['ECG', 'EGG', 'Behaviour']
2025-11-24 12:00:01,350 - INFO - Found spike file for sub-001: /data/sub-001/ses-01/physio/sub-001_gastric.smrx
2025-11-24 12:00:15,500 - INFO - Spike extraction complete for Rumble Recognition.
...
2025-11-24 12:05:30,123 - INFO - Preprocessing complete for participant: sub-001
```
This log file gets moved into the `derivatives_sub-###\logs\` folder upon completion of the preprocessing run. 

If you run multiple subjects, then you also get a high-level log that is saved within the `derivatives` directory. 
This looks something like:
```
2025-11-24 12:00:00,123 - INFO - Logging session started. Global log file: /data/derivatives/preprocessing_log_20251124_120000.log
2025-11-24 12:00:00,245 - INFO - Debug mode is OFF
2025-11-24 12:00:00,246 - INFO - Preprocessing option: Multiple Subjects
2025-11-24 12:00:00,247 - INFO - Parallel processing: True
2025-11-24 12:00:00,248 - INFO - Participant IDs: ['sub-001', 'sub-002', 'sub-003']
2025-11-24 12:00:01,100 - INFO - Starting processing for participant: sub-001
2025-11-24 12:01:45,234 - INFO - Starting processing for participant: sub-002
```

