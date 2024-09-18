Pre-requisites: 
- obtain smr files, 1 file per trial (h5 work, can skip step 1 if you have these)
- obtain csv files with swing & stance times (sometimes these are referred to as phase files)
- set up directory structure with the trial data 

Steps:
- in virtual environment, run 'run_everything.py'

Explanation of run_everything.py: 
1) run batch_convert.py 
    - input which directories you want processed
    - creates h5 sub directories
2) run step_table_initialize.py on each group
    - input directory containing h5 files
    - input directory containing csv files (phase files)
    - see "About step_table"
    - default statistics calculated in table for each step: 
        - step duration
        - stance duration
        - swing duration
3) run desired statistics:
    - animal_avgs.py
    - group_comparison.py