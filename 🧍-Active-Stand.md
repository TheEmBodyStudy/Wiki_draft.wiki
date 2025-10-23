The Active Stand Test is a diagnostic procedure designed to assess orthostatic intolerance. The protocol involves participants lying horizontally for 2 minutes before standing for 3 minutes while physiological responses are monitored. Participants verbally report any physiological symptoms they experience throughout.

🖥️[Equipment and Installation](https://github.com/Hannah-Savage/Wiki_draft/wiki/Active-Stand:-Equipment-and-Installation)

▶️[Running the task](https://github.com/Hannah-Savage/Wiki_draft/wiki/%F0%9F%A7%8D-Active-Stand:-Running-the-task)

ℹ️ [Additional Information](link)


We have a page with ❗️[trouble shooting](https://github.com/Hannah-Savage/RumbleRecognition/wiki/Trouble-Shooting)❗️ solutions for issues we encountered.


# Task Implementation
### Core Files
- `active_stand.py`: Main implementation
- `config.yaml`: Supporting configuration file

## Data Collection
The task generates a structured TSV file (`sub-###_active_stand.tsv`) containing:
- Participant ID
- Date (YYYY-MM-DD)
- Time (HH:MM:SS)
- Experiment Version
- Timing data:
  - Timepoint
  - Time (seconds)
  - Timepoint Label

## Data Structure
```
Raw_data/
  └── sub-###/
      └── ses-##/
          ├── beh/
          │   └── sub-###_active_stand.tsv
          ├── physio/
          └── logs/
```

## Integration Features
- Automated timing control
- Multi-channel physiological recording
- Standardized data formatting
- Quality control measures

## Running the Task

### Via Em-Body Start Menu (Recommended)
1. Launch `embody_start.py`
2. Enter participant details
3. Select save directory
4. Choose Active Stand Test from menu

[INSERT PROTOCOL DIAGRAM]
*Visual timeline of the Active Stand Test protocol*

## Related Documentation
- [Preprocessing Guide](../preprocessing/active-stand-preprocessing.md)
- [Hardware Setup](../installation/hardware-setup.md)
- [Data Analysis](../analysis/orthostatic-analysis.md)