# Technical documentation for Open APC Sweden
Ulf Kronman, 2017-04-03

## Swedish pre-processing

Script: /python/se/clean\_and\_merge\_apc\_files.py -l se_SV.UTF-8

Uses: Reads list of files to process from ../data/apc\_file\_list.txt

Function: 

* Merges APC files
* Changes SANT/FALSKT to TRUE/FALSE
* Changes comma (,) decimal delimiter to period (.) decimal delimiter
* Removes big number whitespace formatting from Excel
* Checks for duplicate DOIs

Result: as TAB delimited in /data/apc\_se\_merged.tsv

## Main enrichment process

Script: /python/se/apc\_csv\_processing.py -l se\_SV.UTF-8 ../data/apc_se_merged.tsv

Uses: /data/apc_se_merged.tsv

Result: /python/out.csv

## Swedish post-processing

Script: /python/se/normalise\_and\_copy.py

Uses: /python/out.csv

Result: /data/apc_se.csv

## Analysis

Script: statistics.Rmd

Uses: /data/apc_se.csv

Result: statistics.md