INFO HERE

**High-level log** (directory-level):
- Pipeline progress markers
- Version checks
- Participant list
- Overall start/completion
- Location: `derivatives/preprocessing_log_{timestamp}.log`

**Subject-level logs** (one per participant):
- All task and channel processing events
- Spike extraction details
- Data updates
- HTML generation status
- Location: `derivatives/{participant_id}/preprocessing_log_{participant_id}_{timestamp}.log`



```
┌──────────────────────────────────────┐
│  prepro_config.yaml                  │
│  ├─ preprocessing_option             │
│  ├─ parallel_processing              │
│  ├─ number_of_cores                  │
│  └─ participant_id: [sub-001, ...]   │
└──────────────────────────────────────┘
           │
           ▼
┌──────────────────────────────────────────────────┐
│ run_prepro_config()                              │
│                                                  │
│ global_logger = setup_global_logger(...)         │
│ ├─ Name: EMBODY_GLOBAL                          │
│ ├─ File: preprocessing_log_*.log                 │
│ └─ Output: [Console Handler] [File Handler]      │
│                                                  │
│ For each participant:                            │
│   subject_logger = setup_subject_logger(...)     │
│   ├─ Name: EMBODY_SUBJECT_{participant_id}      │
│   ├─ File: preprocessing_log_{pid}_*.log         │
│   └─ Output: [File Handler Only]                 │
│                                                  │
│   All preprocessing uses subject_logger:         │
│   ├─ Task processing                             │
│   ├─ Spike extraction                            │
│   ├─ Channel processing                          │
│   └─ HTML generation                             │
│                                                  │
│   close_logger(subject_logger)                   │
│                                                  │
│ close_logger(global_logger)                      │
└──────────────────────────────────────────────────┘
           │
           ▼
┌──────────────────────────────────────────────┐
│ File System Structure                        │
│                                              │
│ derivatives/                                 │
│ ├─ preprocessing_log_20251124_120000.log    │
│ │  ├─ [INFO] Logging session started         │
│ │  ├─ [INFO] Participant IDs: [sub-001, ...] │
│ │  ├─ [INFO] Starting processing: sub-001    │
│ │  ├─ [INFO] Starting processing: sub-002    │
│ │  └─ [INFO] All participants completed      │
│ │                                            │
│ ├─ sub-001/                                  │
│ │  ├─ preprocessing_log_sub-001_120000.log  │
│ │  │  ├─ [INFO] === Starting sub-001 ===    │
│ │  │  ├─ [INFO] Created folder               │
│ │  │  ├─ [INFO] Running task: ...            │
│ │  │  └─ [INFO] Preprocessing complete      │
│ │  │                                         │
│ │  ├─ index.html                            │
│ │  ├─ Rumble_Recognition/                   │
│ │  └─ logs/                                  │
│ │     └─ preprocessing_log_sub-001_*.log    │
│ │        (Auto-moved here at end)            │
│ │                                            │
│ ├─ sub-002/                                  │
│ │  ├─ preprocessing_log_sub-002_120000.log  │
│ │  ├─ index.html                            │
│ │  ├─ task_results/                         │
│ │  └─ logs/                                  │
│ │     └─ preprocessing_log_sub-002_*.log    │
│ │                                            │
│ └─ ... (more subjects)                       │
└──────────────────────────────────────────────┘
```

**Example Output**:
```
2025-11-24 12:00:00,123 - INFO - Logging session started. Global log file: /data/derivatives/preprocessing_log_20251124_120000.log
2025-11-24 12:00:00,245 - INFO - Debug mode is OFF
2025-11-24 12:00:00,246 - INFO - Preprocessing option: Multiple Subjects
2025-11-24 12:00:00,247 - INFO - Parallel processing: True
2025-11-24 12:00:00,248 - INFO - Participant IDs: ['sub-001', 'sub-002', 'sub-003']
2025-11-24 12:00:01,100 - INFO - Starting processing for participant: sub-001
2025-11-24 12:01:45,234 - INFO - Starting processing for participant: sub-002
```

### Subject Logger (`EMBODY_SUBJECT_{participant_id}`)

**Purpose**: Captures all task- and channel-specific events for a single participant  
**Scope**: Unique per participant (critical for parallel processing)  
**Output**: File only (no console) to keep parallel output clean  
**Output Location**: `{derivatives}/{participant_id}/preprocessing_log_{participant_id}_{timestamp}.log`  
**Key Events**:
- Subject initialization
- Directory creation
- Task processing start
- Spike file detection and extraction
- Channel processing
- Function dispatch and results
- Data file updates
- HTML generation
- PDF conversion
- Completion marker

**Example Output**:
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
