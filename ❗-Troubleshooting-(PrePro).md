## [Spike Extraction and Trimming](https://github.com/TheEmBodyStudy/Wiki_draft/wiki/Spike-Extraction-and-Trimming)
❗ **Extraction is empty**

*_Solution:_* This is most likely due to the numpy version you have installed being incompatible with the sonpy package used to read the Spike (CED) files. Uninstall your numpy and reinstall version numpy~=1.23.5.



❗ **Your START and END markers are different**

*_Solution:_* Edit from Line 221 of `spike_extraction_trim.py` to match the markers you used.



❗ **Your IN-TASK markers are different**

*_Solution:_* In each task physiology function file (e.g. `emotion_ecg.py`, `emotion_egg.py`, `emotion_rsp.py`), find the part where plots are created, and edit the match the ones that you used.




***
## SOFTWARE ARCHITECTURE:
The following software architecture maps might help you to locate the source of your problem:


### Preprocess Data:
<img width="917" height="1751" alt="image" src="https://github.com/user-attachments/assets/9dc96b8a-b64c-4f77-bd5b-ce4e57531493" />