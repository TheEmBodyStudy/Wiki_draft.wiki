## Accessing the Data Copy GUI 
Sharing sub-sets of large datasets can be a time-consuming process; identifying eligible participants, finding and copying their data etc. To make the sharing of data collected using the Em-Body Toolkit as easy as possible we have included the `Copy Data` interface. 

Select `Copy Data` from the Main Menu:

<img width="560" height="300" alt="image" src="https://github.com/user-attachments/assets/b9f8bbef-9927-4c4d-a3ea-4c3118950f55" />


***

The Data Copy GUI will appear:  

<img width="600" height="400" alt="image" src="https://github.com/user-attachments/assets/6e95c153-6c86-46a8-8bef-4d13d8fec72a" />


## How to use the Data Copy GUI:
### 1. Load REDCap CSV: 
Click `Load REDCap CSV` to open the file browser where you can select the REDCap data file that you wish to identify your sub-sample from. 

### 2. Select the columns from the CSV file that you want to copy: 
You can select the data columns to keep in your export (always keep record_id!). You can `Select All` columns for a questionnaire/task, or clicking on the expander allows you to select individual items/questions.

<img width="797" height="357" alt="image" src="https://github.com/user-attachments/assets/4a4ab285-0d87-4f2c-ab95-b98398464285" />

There is an additional nested structure for the Demographic variables: 

<img width="795" height="367" alt="image" src="https://github.com/user-attachments/assets/a3b397b7-f88e-49fe-b711-0d914344d142" />

### 3. Filter the data:
You can then apply filters to the data where - Group == if this condition is met (+ Add Rule == AND other conditions). For example, here we are filtering for people who have a regular menstrual cycle, who are women, and aged 25. If you click `Apply Filters and Preview` you will see a preview of the dataframe you have created. You can export the filtered dataframe to a CSV by clicking 'Export Filtered DF' or '`Save Filtered CSV and Copy`.

<img width="805" height="469" alt="image" src="https://github.com/user-attachments/assets/761707be-30ee-4651-b279-f55c29d64ac0" />


### 4. Select which task files to copy
You may also want to copy a selection of tasks for the individuals that you have identified (i.e. how did people who have a regular menstrual cycle, who are women, and aged 25 perform experience the Video Task). To select the relevant files, click `Select Raw Data Folder` to find the location of your raw data (this must be in the format of the Em-Body Toolkit), and then click `Select Destination Folder` to select the place where your data will be copied to. The data will be copied to a folder called `EmBody_Data_Copy_YYYY_MM_DD`. 

Click on the `icon of the task` that you want to copy, and make sure you have selected/deselected to copy the `behavioural files` (.tsv), and/or the `physiology files` (.smrx + s2rx).

<img width="573" height="668" alt="image" src="https://github.com/user-attachments/assets/4c2a1131-93cd-40c1-b716-75dbf9b5f837" />

### 5. Copy the data files
Click `Start Copy Selected` and watch the files be transferred. A progress bar shows you how it is doing, and the log keep track of the files that have been copied.

