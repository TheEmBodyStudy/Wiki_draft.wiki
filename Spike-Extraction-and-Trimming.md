# Conversion: `.smrx` to `.tsv`

The first step of the preprocessing toolkit (if any form of physiological data is selected), is to convert the file from a Spike file (`.smrx`) to a `.tsv` file; this ensures compatibility with whatever software tools you would like to analyse the data with. 

### `spike_extraction_df()` 

1. **Extracts data**: It uses `spike_extraction()` to retrieve channel data from the spike file.
    1. **Channel data**: Numerical data from all channels, which are rounded to 5 decimal places.
    2. **Text markers**: Time-based markers and their associated strings from text-mark channels.
    
    The extracted data for each channel is stored in a dictionary format with the following information:
    - Channel index
    - Sampling rate
    - Units of the data
    - Data values (either numerical or text markers)

    The function saves the extracted data in a formatted text file at the specified `save_dir` location.

 It then creates a structured DataFrame from the extracted spike data by: 

2. **Creates a DataFrame**: 
- The function creates a DataFrame with a `ticks_index` as a common index across all channels.
- Amplitude data for numerical channels is added as columns.
- Marker channel data (text markers) is merged based on the common `ticks_index`.

3. **Calculates raw time**: 

- A `raw_time_s` column is created based on the highest `ticks_index` divided by 1000 (to convert to seconds).

# Trim data between "START TASK" and "END TASK" markers

4. **Trims data**: 
- The DataFrame is trimmed based on the indices of "START TASK" and "END TASK" markers.
- A new column, `time_since_start_s`, is added, along with `time_since_start_min` for convenience.

5. **Saves DataFrames**:
- The untrimmed DataFrame is saved to a CSV file (`untrimmed_channel_data.csv`).
- The trimmed DataFrame is saved to a CSV file (`trimmed_channel_data.csv`).

6. **Saves metadata**: 

- A YAML file containing metadata about each channel (index, sampling rate, and units) is saved in the specified `save_dir`.


