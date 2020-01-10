## Melt Example
A zip archive containing example files can be downloaded from the following link [melt_example.tar.gz](https://github.com/FenyoLab/transposcope/files/4043026/melt_example.tar.gz)

This example file makes use of simulated TIPseq data.

```
melt_example
├── bam
│   ├── NA12878.chr22.example.bam
│   └── NA12878.chr22.example.bam.bai
├── melt_example.vcf
└── reference
    ├── Homo_sapiens_L1.L1HS.fa
    ├── Homo_sapiens_L1.L1HS.fa.fai
    └── hg38
        └── chr22.fa
```
| Filename | Description |
|-|-|
|/bam/simtipseq.chr22.example.bam| bam file containing reads aligned to the hg19 reference genome|
|/bam/simtipseq.chr22.example.bam.bai| BAM index file|
|melt_example.vcf| Defines the regions flanking the insertions|
|/reference/Homo_sapiens_L1.L1HS.fa| reference sequence for the mobile element|
|/reference/Homo_sapiens_L1.L1HS.fa.fai| FASTA index file|
|/reference/hg38/|Folder containing the reference genome chromosomes
|/reference/hg38/chr22.fa| This example only contains insertions in chromosome 22|

---
### Processing the example with TranspoScope

To run TranspoScope using the example files, first install TranspoScope ([instructions](https://github.com/FenyoLab/transposcope/wiki#installation-instructions)). 

Next, download the example archive ([melt_example.tar.gz](https://github.com/FenyoLab/transposcope/files/4043026/melt_example.tar.gz)) and navigate to the directory in which the file was downloaded.

Then:

1. Extract the files
```console
tar -zxvf melt_example.tar.gz
```
2. Navigate to the extracted directory
```console
cd melt_example
```
3. Run TranspoScope align
```console
transposcope align melt melt_example.vcf /bam/simtipseq.chr22.example.bam reference/Homo_sapiens_L1.L1HS.fa reference/hg38/ melt_example
```
4. Two folders will be created, 'output' and 'web'. To view the coverage using the viewer run:
```console
transposcope view web
```
5. To stop the viewer press ctrl+c when the terminal window is selected
kkj