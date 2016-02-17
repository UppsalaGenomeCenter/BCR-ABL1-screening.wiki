### Workflow for PacBio BCR-ABL1 mutation screening

#### Step 1. Register samples in text file and in the web system
As soon as new samples have been delivered, update the sample information in the file 'bcr-abl1_sample_list_with_primers.txt'. Go to the clamp directory and open the file in your favorite text editor:
```
$ cd ~/Desktop/clamp
$ emacs bcr-abl1_sample_list_with_primers.txt &
```
Add all necessary fields (runId, sampleId, primerId, site and date) for each of the new samples to be analyzed. The fields must be separated by tab '\t' characters. PrimerIds are either 'BCR-ABL1_Major' or 'BCR-ABL1_Minor' and the spelling needs to be correct. The site field is 'UU' for all clinical samples from Uppsala.

Next, go to http://pele.farmbio.uu.se/cml/ and log in using your password. Click on 'Admin' link, then 'Register Samples'. Copy/paste all the newly added sample rows from 'bcr-abl1_sample_list_with_primers.txt' into the form and click on the box 'check'. If no problems occurred in the naming of samples click 'save' on the next page.

#### Step 2. Run 'reads of insert' plugin in SMRT portal
When the PacBio run is complete, log on to the SMRT portal using your personal user ID. Click on 'Create New' and select the SMRT cell containing the data for the patient to be analyzed. Select 'RS.ReadsOfInsert' under the 'Protocols', assign a job name for the analysis (for example 'runID_XXX_X_ccs_reads') and click on the 'Start' button. 

#### Step 3. Store result files on a local computer
Create a new directory named 'run_id_XXX_X' using the following commands:

```
$ cd ~/Desktop/clamp/pacdata/bcr-abl1
$ mkdir runID_XXX_X
```

When the 'RS.ReadsOfInsert' plugin is done, download the FASTQ and PDF files to the newly created directory. The FASTQ file should then be renamed using commands similar to the ones below (depending on the naming of the downloaded files).
``` 
$ mv runID_XXX_X_reads_of_insert.fastq.txt runID_XXX_X_reads_of_insert.fastq 
```

Running the command 'ls -l' in the directory should give output that look as below (in this example runID_XXX_X is cba_001_1):

```
igp-47-96:cba_001_1 ugc$ ls -l
total 50400
-rw-r-----@ 1 ugc  staff   236K Mar 31 16:28 cba_001_1.pdf
-rw-r-----@ 1 ugc  staff    24M Mar 31 16:28 cba_001_1_reads_of_insert.fastq.gz
```

#### Step 4. Run the BCR-ABL1 mutation screening analysis
Go to the directory 'clamp' and start R.
``` 
$ cd ~/Desktop/clamp
$ R 
```

#### Step 5. Perform QC on the run and analysis
In R, run the program clamp.R
``` 
> source("clamp.R")
> screenMutationsBatch()
```
This will process all new samples in the 'bcr-abl1_sample_list_with_primers.txt' file. A number of files will be created in the run directory for each sample. Running the same ls -l command as in the example above now gives:
```
gp-47-96:cba_001_1 ugc$ ls -l
total 130856
-rw-r--r--@ 1 ugc  staff    241497 Mar 18 15:38 cba_001_1.pdf
-rw-rw----  1 ugc  staff      5062 Mar 24 11:41 cba_001_1_mutations_final.txt
-rw-rw----  1 ugc  staff      4782 Mar 24 11:41 cba_001_1_mutations_raw.txt
-rw-rw----  1 ugc  staff  38436537 Mar 19 16:09 cba_001_1_reads_of_insert.fasta
-rw-r--r--@ 1 ugc  staff  25562696 Mar 18 15:29 cba_001_1_reads_of_insert.fastq.gz
-rw-rw----  1 ugc  staff   2736583 Mar 19 16:09 cba_001_1_reads_of_insert_filtered.fasta
```
Unless any files with prefix 'QC_FAILED_' are found in the directory, most of the mutations were screened high coverage and it is possible to proceed to Step 6. If a 'QC_FAILED_' file exists a more thorough troubleshooting is required.

#### Step 6. Analyze results from minor variant calling plugin
In SMRT portal, run the RS_Minor_Variant plugin to screen for any additional mutations not included in the BCR-ABL1 mutation list. Select 'bcr_13_abl1' as reference. It is a good idea to start this analysis at the same time as 'reads of insert' (step 2) to save some time. When analysis is ready, download the variant result file (either CSV or VCF) to a local computer and look at the results. If the file contains more variants of frequency at least 5% than what was reported in the final mutation text file, these mutations should be analyzed in more detail (ask Adam to help out with this). Otherwise continue to step 7.  

#### Step 7. Upload result files into web based system
Go back to the web system (http://pele.farmbio.uu.se/cml/) and upload the results. Once logged in to the system, click the 'Admin' link and then 'Upload Files'. Select the mutation results text file (suffix final.txt), the raw reads file (fastq.gz) and the report file (.pdf). Then click the submit button. The results should be imported into the system!

#### Step 8. Send a mail to inform that mutation results are ready! 
Inform everyone in the group that new results are ready. Send a mail using the template below:
```
Subject: 
[CML PacBio] BCR-ABL1 mutation analysis of samples - week XX 2015
```
```
Message: 
New BCR-ABL1 mutation results are ready (http://pele.farmbio.uu.se/cml/). 
Known mutations of at least 0.5% frequency have been screened in the samples below. 
At least 500X coverage is required at a mutational position in order to class it as positive or negative. 
Mutation sites with coverage lower than 500 are classed as unresolved. 
The minor variant calling analysis plugin has been run on all samples, 
to detect any new previously unknown mutations with frequency of at least 5%.
*** samples ***
run_id_1 sample_id_1
run_id_2 sample_id_2
...
```

