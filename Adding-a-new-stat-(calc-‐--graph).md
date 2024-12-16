If stat you want is not already included in step_table.csv:

1) Add to step_table_initialize.py
- Might require adding in segmental_calc.py, calculate_hip_to_toe.py, or most likely stepwisedata_calc.py. 
- May also require making a new script, eg calculate_hip_to_toe.py
2) Edit useful_imports.py:
- add stat to get_numeric_col_names()
- as appropriate, edit get_position_stats(), get_continuous_stats(), get_joints(), and/or get_segments()

Once stat is present in step_table.csv:

3) Edit avg_group_compare_graphs.py
- add to stats list in main(), add to ylimits dict at top of script, add to y labels dictionary
