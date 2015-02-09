### Workflow for PacBio BCR-ABL1 mutation screening

#### Step 1. Register samples in the BCR-ABL1 reporting system
As soon as new samples have been delivered, go to http://pele.farmbio.uu.se/cml/ and log in using your password. Click on 'Admin' link, then 'Register Samples'. For each sample write the run ID and original sample ID in the text box (separated by white space). The date column can be left empty and the sample will then automatically be assigned todays date. Click on the box 'check'. If no problems occurred in the naming of samples click 'save' on the next page.

#### Step 2. Run 'reads of insert' plugin in SMRT portal
When the PacBio run is complete, log on to the SMRT portal using your personal user ID. Click on 'Create New' and select the SMRT cell containing the data for the patient to be analyzed. Select 'RS.ReadsOfInsert' under the 'Protocols', assign a job name for the analysis (for example 'runID_XXX_X_ccs_reads') and click on the 'Start' button. 

#### Step 3. Store result files on a local computer
Create a new directory named 'run_id_XXX_X' using the following commands:

```
$ cd ~/Desktop/bcr_abl1_screening/pacdata
$ mkdir runID_XXX_X
```

When the 'RS.ReadsOfInsert' plugin is done, download the FASTA, FASTQ and PDF files to the newly created directory. The FASTA and FASTQ files should then be renamed using commands similar to the ones below (depending on the naming of the downloaded files).
```
$ mv runID_XXX_X_reads_of_insert.fasta.txt runID_XXX_X_reads_of_insert.fasta ## Renaming of FASTA file
$ mv runID_XXX_X_reads_of_insert.fastq.txt runID_XXX_X_reads_of_insert.fastq ## Renaming of FASTQ file
```

Running the command 'ls -l' in the directory should give output that look similar to this:

[TODO: add ls -s command here!]

#### Step 4. Run the BCR-ABL1 mutation screening analysis
[TODO: add R commands here!]

#### Step 5. Perform QC on the run and analysis
[TODO: add some criteria here]

#### Step 6. Upload result files into web based system
[TODO: manually upload the fastq and mutation file in a web form. At the same time enter information about the run]