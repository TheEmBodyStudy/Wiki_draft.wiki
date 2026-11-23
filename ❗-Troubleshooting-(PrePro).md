-------

###  For general troubleshooting questions see [this page](https://github.com/TheEmBodyStudy/Wiki_draft/wiki/Getting-Started#general-troubleshooting)!

-------

## [Spike Extraction and Trimming](https://github.com/TheEmBodyStudy/Wiki_draft/wiki/Spike-Extraction-and-Trimming)
❗ **Extraction is empty**

*_Solution:_* This is most likely due to the numpy version you have installed being incompatible with the sonpy package used to read the Spike (CED) files. Uninstall your numpy and reinstall version numpy~=1.23.5.



❗ **Your START and END markers are different**

*_Solution:_* Edit from Line 221 of `spike_extraction_trim.py` to match the markers you used.



❗ **Your IN-TASK markers are different**

*_Solution:_* In each task physiology function file (e.g. `emotion_ecg.py`, `emotion_egg.py`, `emotion_rsp.py`), find the part where plots are created, and edit the match the ones that you used.




***
## SOFTWARE ARCHITECTURE:
The following software architecture map might help you to locate the source of your problem:

<img width="917" height="1751" alt="image" src="https://github.com/user-attachments/assets/92dd3f19-dc53-4b96-a918-7558f2a27111" />