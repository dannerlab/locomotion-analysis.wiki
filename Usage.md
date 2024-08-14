Pre-requisites: 
- obtain smr files, 1 file per trial (h5 work, can skip step 1 if you have these)
- obtain csv files with swing & stance times (sometimes these are referred to as phase files)

Steps
1) run batch_convert.py 
    - input which directories you want processed
    - creates h5 sub directories
2) run raw_data_assembly.py on each group
    - input directory containing h5 files
    - input directory containing csv files (phase files)
    - see "About step_table"
    - default statistics calculated in table for each step: 
        - step duration
        - stance duration
        - swing duration
3) run desired statistics:
    - get_x_stats.py
    - 
