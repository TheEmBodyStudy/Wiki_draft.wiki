The Active Stand Test is a diagnostic procedure designed to assess orthostatic intolerance. The protocol involves participants lying horizontally for 2 minutes before standing for 3 minutes while physiological responses are monitored. Participants verbally report any physiological symptoms they experience throughout.

# Equipment:
### 🛏️ Camping bed 
We use [this one](https://www.amazon.co.uk/dp/B0DZH7PX18/?tag=yaptor01-21)

### 🌡️Physiological Recording Equipment
We use equipment from [CED](https://ced.co.uk/).
* [1902 isolated pre-amplifier](https://ced.co.uk/products/1902in)
* [Power1401-3A](https://ced.co.uk/products/pow3in)
* Laptop running [Spike2](https://ced.co.uk/products/spkovin)


***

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

## Protocol Structure

### Phase 1: Horizontal Position
- Duration: 2 minutes
- Position: Lying horizontal on camping bed
- Continuous physiological recording

### Phase 2: Standing Position
- Duration: 3 minutes
- Position: Standing
- Continuous monitoring
- Automated timing sequence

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