# Intro and prep

`cellranger` has small handful of counting algorithms depending on what type of data you have. We'll focus on GEX and VDJ data. There are two ways to get what you need out of these data. One is to run `cellranger multi`, which will jointly process the GEX and VDJ for the same cells. I've always been unclear on how it handles data that's missing in either assay and what sort of joint calling it's doing to determine which cells get filtered or not. It also requires some config .csv files that require specific formatting that I never remember. For those reasons, I process the GEX and VDJ separately with `cellranger count` and `cellaranger vdj`, respectively.


> ```
> ls /home/sramacha/data_delivery/umgc/2024-q4/20241106_AV242002_Aviti5_Run_058_11_06_24/Ramachandran_Project_029-merged/*TCR*R1*fastq.gz | xargs -n1 basename | sed 's|_S[1-9]_R1_001.fastq.gz||' > samples_029_TCR.txt
> ls /home/sramacha/data_delivery/umgc/2024-q4/20241106_AV242002_Aviti5_Run_058_11_06_24/Ramachandran_Project_029-merged/*GEX*R1*fastq.gz | xargs -n1 basename | sed 's|_S[1-9]_R1_001.fastq.gz||' > samples_029_GEX.txt
> ls /home/sramacha/data_delivery/umgc/2024-q4/20241106_AV242002_Aviti5_Run_058_11_06_24/Ramachandran_Project_031-merged/*TCR*R1*fastq.gz | xargs -n1 basename | sed 's|_S[1-9]_R1_001.fastq.gz||' > samples_031_TCR.txt
> ls /home/sramacha/data_delivery/umgc/2024-q4/20241106_AV242002_Aviti5_Run_058_11_06_24/Ramachandran_Project_031-merged/*GEX*R1*fastq.gz | xargs -n1 basename | sed 's|_S[1-9]_R1_001.fastq.gz||' > samples_031_GEX.txt
> ```

## `cellranger count`



## `cellranger vdj`