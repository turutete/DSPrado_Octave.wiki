# **store_filter.m**

Function specifically created for **__filters_design.m__**.

status=store_filter(filename, Num, Den)

This funtion stores the Numerator and Denominator of a filter in a file. The funtion allows the user to select the path where to store the file.

The format of the file is a cpp standard ANSI C file. Just changing the suffix 'cpp' by 'c' the file can be used into a C project.

Function returns true when file has been successfully created or false if not