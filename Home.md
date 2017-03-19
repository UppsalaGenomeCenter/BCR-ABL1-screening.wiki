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
When the PacBio run is complete, log on to the SMRT portal using your personal user ID. Click on 'Create New' and select the SMRT cell containing the data for the patient to be analyzed. Select 'RS.ReadsOfInsert.1' under the 'Protocols', assign a job name for the analysis (for example 'runID_XXX_X_ccs_reads') and click on the 'Start' button. 

#### Step 3. Store result files on a local computer
Create a new directory named 'run_id_XXX_X' using the following commands:

```
$ cd ~/Desktop/clamp/pacdata/bcr-abl1
$ mkdir runID_XXX_X
```

When the 'RS_ReadsOfInsert.1' plugin is done, download the FASTQ file to the newly created directory. The FASTQ file should then be renamed using commands similar to the ones below (depending on the naming of the downloaded files).
``` 
$ mv runID_XXX_X_reads_of_insert.fastq.txt runID_XXX_X_reads_of_insert.fastq 
```

Running the command 'ls -l' in the directory should give output that look as below (in this example runID_XXX_X is cba_002_1):

```
igp-47-96:cba_001_1 ugc$ ls -l
total 50400
-rw-r-----@ 1 ugc  staff    24M Mar 31 16:28 cba_002_1_reads_of_insert.fastq
```

#### Step 4. Run the BCR-ABL1 mutation screening analysis
Go to the directory 'clamp' and start R.
``` 
$ cd ~/Desktop/clamp
$ R 
```

#### Step 5. Perform QC on the run and analysis
In R, run the program 'clamp_bcr-abl1.R'
``` 
> source("clamp_bcr-abl1.R")
> screenMutationsCML()
```
This will process all new samples in the 'bcr-abl1_sample_list_with_primers.txt' file. A number of files will be created in the run directory for each sample. Running the same ls -l command as in the example above now gives:
```
igp-47-94:cba_002_1 adame789$ ll
total 313072
-rw-rw----  1 adame789  staff   1.7K Oct 25 13:36 cba_002_1_analysis_log.txt
-rw-rw----  1 adame789  staff   119K Oct 25 13:36 cba_002_1_bcr-13-abl1_snpcalls_refassign.txt
-rw-rw----  1 adame789  staff    13K Oct 25 13:36 cba_002_1_bcr-14-abl1_QC.pdf
-rw-rw----  1 adame789  staff   4.5K Oct 25 13:36 cba_002_1_bcr-14-abl1_clonal_distribution.pdf
-rw-rw----  1 adame789  staff   407B Oct 25 13:36 cba_002_1_bcr-14-abl1_clonal_distribution.txt
-rw-rw----  1 adame789  staff   788B Oct 25 13:36 cba_002_1_bcr-14-abl1_denovo_snps.txt
-rw-rw----  1 adame789  staff   126B Oct 25 13:36 cba_002_1_bcr-14-abl1_low_coverage.txt
-rw-rw----  1 adame789  staff   4.4M Oct 25 13:36 cba_002_1_bcr-14-abl1_mutations_E255K.txt
-rw-rw----  1 adame789  staff   4.6M Oct 25 13:36 cba_002_1_bcr-14-abl1_mutations_F359I.txt
-rw-rw----  1 adame789  staff   4.6M Oct 25 13:36 cba_002_1_bcr-14-abl1_mutations_F359V.txt
-rw-rw----  1 adame789  staff   4.8M Oct 25 13:36 cba_002_1_bcr-14-abl1_mutations_H396R.txt
-rw-rw----  1 adame789  staff   5.0M Oct 25 13:36 cba_002_1_bcr-14-abl1_mutations_T315I.txt
-rw-rw----  1 adame789  staff   7.1K Oct 25 13:36 cba_002_1_bcr-14-abl1_mutations_final.txt
-rw-rw----  1 adame789  staff   8.6K Oct 25 13:36 cba_002_1_bcr-14-abl1_mutations_raw.txt
-rw-rw----  1 adame789  staff   133K Oct 25 13:36 cba_002_1_bcr-14-abl1_snpcalls.txt
-rw-rw----  1 adame789  staff   125K Oct 25 13:36 cba_002_1_bcr-14-abl1_snpcalls_refassign.txt
-rw-rw----  1 adame789  staff    15K Oct 25 13:36 cba_002_1_candidate_isoforms.txt
-rw-rw----  1 adame789  staff   549K Oct 25 13:36 cba_002_1_identical_reads.fasta
-rw-r-----  1 adame789  staff    33M Oct 25 13:36 cba_002_1_reads_of_insert.fastq.gz
-rw-rw----  1 adame789  staff    96M Oct 25 13:37 cba_002_1_reads_of_insert_filtered.fastq
```
Unless any files with prefix 'QC_FAILED_' are found in the directory, most of the mutations were screened high coverage and it is possible to proceed to Step 6. If a 'QC_FAILED_' file exists a more thorough troubleshooting is required, but the likely explanation is that insufficient coverage was obtained and the sample needs to be rerun.

#### Step 6. Quality control of coverage data
To assess the quality of the sequencing data, open the quality control pdf (QC.pdf) file and look at the coverage profile. If there is a continuous coverage profile over the whole sequence and the minimum coverage (represented by the red horizontal line) is above 100, then the sample has passed the quality control criteria. If there are any drops in coverage, a more detailed analysis is required.

#### Step 7. Detection of previously unknown mutations
The system automatically screens for previously unknown mutations occurring at a frequency of at least 2.5% among the 500 highest quality reads. If the file 'denovo_snps.txt' exists, then look in to the file. One example of such a file for sample cba_002_1 is shown below:
```
sequence        pos     ref     alt     cov_fwd ref_fwd alt_fwd cov_rev ref_rev alt_rev freq_fwd        freq_rev        freq    annotation
GCCCCCGTTCTATATCATCA[C/T]TGAGTTCATGACCTACGGGA   1002    C       T       174     94      80      317     141     176     0.459770114942529       0.555205047318612       0.521384928716904       T315I
AGTACCTGGAGAAGAAAAAC[T/A]TCATCCACAGAGATCTTGCT   1133    T       A       151     105     41      267     201     56      0.271523178807947       0.209737827715356       0.232057416267943       F359I
AGGGGACACCTACACAGCCC[A/G]TGCTGGAGCCAAGTTCCCCA   1245    A       G       158     137     21      280     250     30      0.132911392405063       0.107142857142857       0.116438356164384       H396R
TGGGCGGGGGCCAGTACGGG[G/A]AGGTGTACGAGGGCGTGTGG   821     G       A       168     149     19      303     272     31      0.113095238095238       0.102310231023102       0.106157112526539       E255K
AGTACCTGGAGAAGAAAAAC[T/G]TCATCCACAGAGATCTTGCT   1133    T       G       151     105     5       267     201     10      0.033112582781457       0.0374531835205993      0.0358851674641148      F359V
```
If there is any row that has a 'NA' in the annotation field, then this corresponds to a potential novel mutation. If such a novel mutation is detected, a more detailed investigation is mutation position is needed before uploading the final results. Otherwise, proceed to Step 8.

#### Step 8. Upload result files into web based system
Go back to the web system (http://pele.farmbio.uu.se/cml/) and upload the results. Once logged in to the system, click the 'Admin' link and then 'Upload Files'. Select the mutation results text file (suffix final.txt), the raw reads file (fastq.gz), the quality control file (QC.pdf) and the log file (analysis_log.txt). If a clonal distribution analysis was performed, two additional files will be created (clonal_distribution.txt and clonal_distribution.pdf). Both these files should also be uploaded in the system. Once all files have been selected, click the submit button and the results are be imported into the system!

#### Step 9. Send a mail to inform that mutation results are ready! 
Inform everyone in the group that new results are ready. Send a mail using the template below:
```
Subject: 
[CML PacBio] BCR-ABL1 mutation analysis of samples - week XX 2016
```
```
Message: 
New BCR-ABL1 mutation results are ready (http://pele.farmbio.uu.se/cml/). Known mutations of at least 0.5% frequency, and previously unknown mutations of at least 5% have been screened in the samples below. At least 100X coverage is required at a mutational position in order to class it as positive or negative. Mutation sites with coverage lower than 100 are classed as unresolved.
*** samples ***
run_id_1 sample_id_1
run_id_2 sample_id_2
...
```