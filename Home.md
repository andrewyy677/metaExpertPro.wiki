## A tutorial with a demo dataset for beginners

### 1. Home directory configuration
![微信截图_20240326100602](https://github.com/andrewyy677/metaExpertPro/assets/111746469/53e7b487-7f9d-4790-ac32-dd3329508d21)
### 2. Input file placement
#### 2.1 DDAraw: DDA raw data files (.d or .mzML format)
![DDAraw tree](https://github.com/andrewyy677/metaExpertPro/assets/111746469/8fc78253-fc8e-4683-be4e-40a8414532a6)
#### 2.2 DIAraw: DIA raw data files (.d or .mzML format)
![DIAraw tree](https://github.com/andrewyy677/metaExpertPro/assets/111746469/e61e61c4-92ed-44c5-88cf-5a7f332554ca)
#### 2.3 fasta: Reference database files (.fasta format)
![fasta tree](https://github.com/andrewyy677/metaExpertPro/assets/111746469/829b49a6-22eb-481c-a9c2-a496f388cef1)
#### 2.4 sampleLable: sample label file for DIA samples (.csv format)
![sampleLabel tree](https://github.com/andrewyy677/metaExpertPro/assets/111746469/0fe19e3d-fb77-46e7-8cf4-3e9033569221)
#### 2.5 software: (eggnog databases)
![software tree](https://github.com/andrewyy677/metaExpertPro/assets/111746469/b1d729f0-69da-447f-ba98-1b48fd565174)

The demo reference database and sample label file have been uploaded to the "demo" folder in the "code" module.
The DDA and DIA raw data files have been deposited to the ProteomeXchange Consortium via the PRIDE partner repository with the dataset identifier PXD041360.

### 3. Part 1: run metaExpertPro for DDA-MS-based spectral library generation and DIA-MS-based peptide and protein quantification.
Run the analysis from the command line:

```
total_dir=/path/to/metaEx

sudo docker run -it --rm \
-u $(id -u):$(id -g) \
-v $total_dir/DDAraw/:/metaEx/DDAraw/ \
-v $total_dir/DIAraw/:/metaEx/DIAraw/ \
-v $total_dir/fasta/:/metaEx/fasta/ \
-v $total_dir/Results/:/metaEx/Results/ \
-v /path/to/fragpipe20.0/:/metaEx/software/fragpipe20.0/ \
guomics2017/metaexpertpro:v2.1 sh /metaEx/src/00.DDAspectrallib/00.DDA.DIA.sh \
--total_dir /metaEx --project_name demo --fragpipe_switch on --diann_switch on --fasta_name IGC_unique.catalogue_modify_shuffle_humanswiss_contam_irt.fasta --dia_threads 40 \
--fragpipe_path /metaEx/software/fragpipe20.0 --db_split 20
```

