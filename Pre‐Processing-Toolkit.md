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
