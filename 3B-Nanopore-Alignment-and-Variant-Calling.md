**May, 2024**

*Egon A. Ozer, MD PhD (<e-ozer@northwestern.edu>)*  
*Ramon Lorenzo Redondo, PhD (<ramon.lorenzo@northwestern.edu>)* 

---

# Long-Read Viral alignment, variant calling, consensus generation, and typing
Using long-read nanopore sequenncing we will assemble a SARS-CoV-2 sample, generate a variant report, and a consensus. We will then check our consensus and the one generated with Illumina to asign the clade and lineage of the virus.

## Perfrom EPI2ME workflow
First, we will test the SARS-CoV-2 specific workflow available in EPI2ME. This workflow takes time to run, so we will initiate it and continue with the exercise while it runs.
We will select the **wf-artic** workflow we downloaded yesterday. We will click on **Run this workflow**, then **continue** while **Run on your computer** is selelcted. On the setup page, we will search for the fastq *COV07735.nanopore.fastq.gz* file inside **nanopore_reads** folder.

<img width="800" src="images/epi2me_1.png">

We will click **Launch Workflow** and the analysis will start.

## Command line minimap2, samtools, and iVar analysis.

In the meantime we will practice a command line assembly and analysis. We will use minimap2 (https://github.com/lh3/minimap2) that is one of the best options for long-read assemblies. Minimap2 will generate a sam file that we will process as yesterday's with samtools to generate a sorted and indexed bam file.
We activate the environment

```
micromamba activate nanopore
```

And run the pipeline

```
cd ~/Downloads/nanopore_reads
minimap2 \
  -ax map-ont \
  ~/Downloads/demo_data/reference/nCoV-2019.reference.fasta \
  COV07735.nanopore.fastq.gz > COV07735.nanopore.sam
samtools view -bS -F 4 COV07735.nanopore.sam > COV07735.nanopore.bam
samtools sort -o COV07735.nanopore_sorted.bam COV07735.nanopore.bam
samtools index COV07735.nanopore_sorted.bam
```

## Trimming and variant calling (check q value!) with iVar

Activate the `alignment` environment

```
micromamba deactivate
micromamba activate alignment
```

Trim primers

```
ivar trim \
	-q 0 \
	-i COV07735.nanopore_sorted.bam \
	-b /home/pathogen/Downloads/demo_data/reference/nCoV-2019.ivar.bed \
	-p COV07735.trimmed
samtools sort -o COV07735.trimmed_sorted.bam COV07735.trimmed.bam
samtools index COV07735.trimmed_sorted.bam
```

Generate pileup file

```
samtools mpileup \
	-aa \
	-A \
	-d 0 \
	-Q 0 \
	--reference /home/pathogen/Downloads/demo_data/reference/nCoV-2019.reference.fasta \
	COV07735.trimmed_sorted.bam \
	> COV07735.pileup.txt
```

Call variants based on pileup output

```
ivar variants \
	-p COV07735.variants \
	-t 0.03 \
	< COV07735.pileup.txt
```

## Generate a consenus sequence

```
ivar consensus \
	-m 10 \
	-q 0 \
	-t 0 \
	-p COV07735.consensus \
	< COV07735.pileup.txt
```

## EPI2ME results

Let's check if EPI2ME has finished and explore the results.
If not, We will go over the output previously generated.

[Download Example Output](https://download-directory.github.io?url=https://github.com/NU-CPGME/aku_genomics_workshop_2024/tree/main/epi2me_output)

## Clade assignment with Nextclade

We will now use **Nextclade** to assign the clade and the quality of our consensus.

1. Go to [https://clades.nextstrain.org/](https://clades.nextstrain.org/)

  <img width="500" src="images/Nextclade_1.png">

2. Select the SARS-CoV-2 reference
  <img width="500" src="images/Nextclade_2.png">
  
3. Load our COV07735.consensus.fa and analyze
  <img width="500" src="images/Nextclade_3.png">

## Exercise:

Let's discuss the results check the tree and repeat with yesterday's consensus.

## Explore Nextstrain

We will check Nextrain web to see the possible analyses we can perform that will be covered tomorrow in **Phylogenetics**

* Go to [https://nextstrain.org/](https://nextstrain.org/)

---

# [Back to table of contents](Home)

---

<a rel="license" href="http://creativecommons.org/licenses/by-sa/4.0/"><img alt="Creative Commons License" style="border-width:0" src="https://i.creativecommons.org/l/by-sa/4.0/88x31.png" /></a><br />This work is licensed under a <a rel="license" href="http://creativecommons.org/licenses/by-sa/4.0/">Creative Commons Attribution-ShareAlike 4.0 International License</a>.