#
<img width="531.5" height="305" alt="Logo_banner" src="https://github.com/user-attachments/assets/a242e9ea-e3e4-4e62-aff2-671d52c68b59" />

The Em-Body Study Toolkit is a comprehensive Python package that streamlines the deployment and analysis of interoception and emotion experiments. This toolbox has been created by the [Clinical and Affective Neuroscience Group at UCL](https://www.ucl.ac.uk/brain-sciences/icn/research/research-groups/clinical-and-affective-neuroscience#:~:text=Clinical%20and%20Affective%20Neuroscience%20Research,heart%2Dbrain%20interactions%20and%20interoception.) ([Prof. Sarah Garfinkel](https://profiles.ucl.ac.uk/78431-sarah-garfinkel)), and is supported by funding from the [Wellcome Trust](https://wellcome.org/).

## <img width="38" height="32" alt="EMBODY_logo" src="https://github.com/user-attachments/assets/dfe7adde-4d59-4360-8a90-6bdc69528c28" /> Features

### 🖥️ Task Deployment
- **Ready-to-Run Interoception and Physiological Reactivity Tasks**: Deployed by PsychoPy
- **Hardware Integration**: Seamless connection with physiological recording devices (CED equipment)
- **Flexible Configuration**: Easy customization of experimental parameters
- **Automated Data Management**: Standardized (BIDS compatible) file naming, saving and organization

### 👩‍💻 Preprocessing Pipeline
- **Automated Workflows**: Standardized preprocessing routines for each task and data-type (manual settings possible)
- **Multi-Signal Processing**: ECG, EGG, respiratory, and behavioral data
- **Quality Control**: Detailed QC reports with manual 
- **Batch Processing**: Handle single or multiple subjects efficiently

## <img width="38" height="32" alt="EMBODY_logo" src="https://github.com/user-attachments/assets/dfe7adde-4d59-4360-8a90-6bdc69528c28" /> Getting Started

> [!TIP] 
> Make sure Python 3.9 is installed and set as your interpreter. [Learn how to set Python 3.9 as your environment](./Python39-Setup)

```bash
# Create and activate virtual environment (requires Python 3.9)
python -m venv .venv
.venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt

# Launch Task Deployment toolkit from PsychoPy
🚀 Open PsychoPy, add embody_start.py to the Runner, then press the green Run / Go button to start the Task Deployment toolkit.
```

<img width="375" height="169.3" alt="image" src="https://github.com/user-attachments/assets/c37fad96-8d7b-4790-b2bf-3afb3b313363" />


```bash
# Launch Preprocessing toolkit (from the command line)
🚀 python prepro_gui_new.py
```

## <img width="38" height="32" alt="EMBODY_logo" src="https://github.com/user-attachments/assets/dfe7adde-4d59-4360-8a90-6bdc69528c28" /> Available Tasks

### Interoception Assessment
1. 🔊 **Rumble Recognition Task**
   - Gastrointestinal interoception assessment
   - Stethoscope-based sound recording
   - Confidence and subjective ratings
   - [Read More →](wiki/tasks/rumble-recognition.md)

2. ❤️ **Heartbeat Discrimination Task with and without Breath hold**
   - Breathhold condition
   - ECG synchronization
   - [Read More →](wiki/tasks/heartbeat-task.md)

3. 🫁 **Respiratory Tasks**
   - Resistance Sensitivity Testing (RRST)
   - Affective Respiratory Task (ART)
   - Breathing pattern analysis
   - [Read More →](wiki/tasks/respiratory-tasks.md)

### Physiological Response Tasks
4. 🔄 **Active Stand Test**
   - Orthostatic challenge protocol
   - Multi-modal physiological recording
   - Continuous blood pressure monitoring
   - [Read More →](wiki/tasks/active-stand.md)

5. 🎭 **Emotion Assessment**
   - Video-based emotion regulation
   - Social evaluative threat paradigm
   - Real-time affect rating
   - [Read More →](wiki/tasks/emotion-tasks.md)

## 🔧 Preprocessing Features

### Signal Processing
- 📈 **ECG Processing**
  - R-peak detection
  - Heart rate variability
  - Artifact correction

-  **EGG Analysis**
  - Gastric rhythm extraction
  - Power spectral analysis
  - Artifact handling

- 🫁 **Respiratory Processing**
  - Breathing cycle detection
  - Volume calibration
  - Pattern analysis



[Learn More About Preprocessing →](wiki/preprocessing/overview.md)

## 📦 Requirements

- Python 3.9
- PsychoPy
- NumPy, SciPy, Pandas
- NeuroKit2
- [Full List →](wiki/installation/requirements.md)

## 📚 Documentation

Explore our comprehensive documentation:
- [Installation Guide](wiki/installation/setup.md)
- [Task Documentation](wiki/tasks/overview.md)
- [Preprocessing Guide](wiki/preprocessing/overview.md)
- [Troubleshooting](wiki/support/troubleshooting.md)

## 🛠️ Support

- [Issue Tracker](https://github.com/Hannah-Savage/Em_Body_toolkit/issues)
- [Contributing Guidelines](CONTRIBUTING.md)
- [Code of Conduct](CODE_OF_CONDUCT.md)

## 📄 License

This project is licensed under [LICENSE TYPE] - see the [LICENSE](LICENSE) file for details.

## 🏆 Citation

If you use Em-Body Toolkit in your research, please cite:
```bibtex
[CITATION PLACEHOLDER]
```

## 🙏 Acknowledgments

[ACKNOWLEDGMENTS PLACEHOLDER]