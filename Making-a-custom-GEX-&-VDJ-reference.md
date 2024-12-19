# Intro and prep
The Macaca mulatta GEX and VDJ references created by the UMGC were built with outdated `cellranger` versions. We also need to make a small edit to the script that fetches the VDJ sequences from IMGT. As such, we'll make our own with references with a local copy of `cellranger` (in this case version 9.0.0).

## local `cellranger` and `fetch-imgt` editing
I downloaded cellranger v9.0.0 on Dec. 19, 2025. [You can use this link to get the latest version](https://www.10xgenomics.com/support/software/cell-ranger/latest). There's a helper script called `fetch-imgt` that pulls down the VDJ gene sequence from [IMGT](https://www.imgt.org). Some of the database versions need to be edited for the constant (C) regions for Macaque and these are just simple logic additions to the python script at `cellranger-9.0.0/lib/bin/fetch-imgt`. I used this [small vignette from 10x](https://kb.10xgenomics.com/hc/en-us/articles/6206590727821-Building-a-custom-reference-for-V-D-J-using-IMGT-tool) as a reference for how to do this. The specific code edit is here:

> ```    
>     c_genes = ["TRAC", "TRBC", "TRDC", "TRGC", "IGHC"]
>     c_label = None
>     if species == "Macaca mulatta":
>         c_query = "7.2"
>     else:
>         c_query = "14.1"
>
>     c_genes2 = ["IGKC", "IGLC"]
>     c_label2 = None
>     if species in ("Mus musculus", "Macaca mulatta"):
>         c_query2 = "7.2"
>     else:
>         c_query2 = "14.1"
> ```

# Creating references
There are a handful of steps we need to perform here but they're pretty straightforward. I'm just gonna enter them in as code, which I ran interactively on the system. Reference generation can be memory hungry so I request a pretty big chunk for the job.

1. Request the interactive job and download the necessary files from [ensembl](https://useast.ensembl.org/Macaca_mulatta/Info/Index) (in this case release 113). Note that the reference FASTA file takes ~30 min to download with `wget`.
> ```
> # Note job ID # for later.
> srun --nodes=1 --ntasks=1 --cpus-per-task=128 --time=04:00:00 --mem=600GB --partition=msibigmem --account=sramacha --x11 --pty bash
> srun: job 28424165 queued and waiting for resources
> srun: job 28424165 has been allocated resources
> wget https://ftp.ensembl.org/pub/release-113/fasta/macaca_mulatta/dna/Macaca_mulatta.Mmul_10.dna.toplevel.fa.gz
>
> wget https://ftp.ensembl.org/pub/release-113/gtf/macaca_mulatta/Macaca_mulatta.Mmul_10.113.gtf.gz
> ```

2. Start the `cellranger`-based work. There's little bash script that sets a bunch of environment variables we'll need.

> ``` 
> source /projects/standard/surgery/aherman/software/cellranger-9.0.0/sourceme.bash
>
> #Pull IMGT and make VDJ ref
> fetch-imgt --genome Mmul_IMGT_VDJ --species "Macaca mulatta"
> cellranger mkvdjref --genome=Mmul_IMGT_VDJ --seqs=Mmul_IMGT_VDJ-mkvdjref-input.fasta
> mkdir IMGT_htmls & mv Macacamulatta_*html IMGT_htmls/
> ```

> ```
> # Write an unzipped .gtf since the mkref command in the next steps does not like gzip-ed files
> cellranger mkgtf \
> Macaca_mulatta.Mmul_10.113.gtf.gz Macaca_mulatta.Mmul_10.113.filtered.gtf \
>  --attribute=gene_biotype:protein_coding \
>  --attribute=gene_biotype:lncRNA \
>  --attribute=gene_biotype:antisense \
>  --attribute=gene_biotype:IG_LV_gene \
>  --attribute=gene_biotype:IG_V_gene \
>  --attribute=gene_biotype:IG_V_pseudogene \
>  --attribute=gene_biotype:IG_D_gene \
>  --attribute=gene_biotype:IG_J_gene \
>  --attribute=gene_biotype:IG_J_pseudogene \
>  --attribute=gene_biotype:IG_C_gene \
>  --attribute=gene_biotype:IG_C_pseudogene \
>  --attribute=gene_biotype:TR_V_gene \
>  --attribute=gene_biotype:TR_V_pseudogene \
>  --attribute=gene_biotype:TR_D_gene \
>  --attribute=gene_biotype:TR_J_gene \
>  --attribute=gene_biotype:TR_J_pseudogene \
>  --attribute=gene_biotype:TR_C_gene
> ```


> ```
> # mkref doesn't like gzip-ed files
> gunzip Macaca_mulatta.Mmul_10.dna.toplevel.fa.gz
> cellranger mkref \
>  --genome=Mmul_GEX \
>  --fasta=Macaca_mulatta.Mmul_10.dna.toplevel.fa \
>  --genes=Macaca_mulatta.Mmul_10.113.filtered.gtf \
>  --nthreads=120 \
>  --memgb=600 \
>  --ref-version=1.0.0
> ```

