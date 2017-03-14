# Technical documentation for Open APC Sweden
Ulf Kronman, 2017-02-25

## Swedish pre-processing

Run python script /python/se/clean\_and\_merge\_apc\_files.py -l se_SV.UTF-8

Reads list of files to process from ../data/apc\_file\_list.txt

Function: 

* Merges APC files
* Changes SANT/FALSKT to TRUE/FALSE
* Changes comma (,) decimal delimiter to period (.) decimal delimiter
* Removes big number whitespace formatting from Excel

Result in /data/apc\_se\_merged.tsv

## Main enrichment process

Run python script /python/se/apc_csv_processing.py -l se_SV.UTF-8 ../data/apc_se_merged.tsv

Uses:

Result: /python/out.csv

## Swedish post-processing

Run python script /python/se/normalise_and_copy.py

Uses: /python/out.csv

Result: /data/apc_se.csv

## Analysis