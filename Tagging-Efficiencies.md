# Introduction
A typical tagging efficiency needs three files
- BG1 : first background run
- RUN : tagging efficiency run, with low current on pb glass
- BG2 : second background run

Tagging efficiencies are processed in two steps.
**(1) A physics class - ProcessTaggEff: **
Run Ant over each tagging efficiency file (BG1, RUN, and BG2) with the physics class ProcessTaggEff

**(2) A program - Ant-makeTaggEff**
Run the program Ant-makeTaggEff, providing the three taggeff files (BG1, RUN, and BG2). Files can be provided in three ways:

- **use option --csv** and provide a CSV (comma separated values) file with the format <BG1, RUN, BG2>
In this case, a database entry will be made for each taggeff result

- **use option --csv-mean** and provide a CSV (comma separated values) file with the format <BG1, RUN, BG2>
In this case, a single database entry will be made as the average of taggeff results

- use option --group and provide the files on the command line

- Option **-n** , or **--nostore** forces no write to the database



# Analysing Tagging Efficiencies for a new Setup
Add Start date (TID) to the file progs/Ant-makeTaggEff.cc