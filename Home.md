# Introduction
Seq2VCF is a bioinformatics tool designed for converting sequencing data into Variant Call Format (VCF) files. This tool is particularly useful in genomic studies where identifying genetic variations is crucial. It streamlines the process of preparing and analyzing sequencing data, making it accessible for researchers and bioinformaticians.

# Dependencies
To use Seq2VCF, ensure you have the following dependencies installed:

* **Python**: v3.5+
* **Java**: OpenJDK 1.8.0_102+
* **Cutadapt**: v2.1+
* **Sabre**: v1.000+
* **BWA**: v0.7.17+
* **Samtools**: v1.8+
* **Bcftools**: v1.15+
* **FastQC**: v0.11.2+

# Glossary
**VCF (Variant Call Format)**: A standard format for storing gene sequence variations.

**FASTQ**: A text-based format for storing nucleotide sequences and their corresponding quality scores.

**Reference Genome**: A digital nucleic acid sequence database used as a reference for sequence alignment.

# Using Seq2VCF
## Step-by-Step Instructions
### Create Directories:

`mkdir Seq2VCF_Project`

`cd Seq2VCF_Project`

### Clone the Repository:

`git clone https://github.com/Mehdibabaeii/BVG-7003-Devoir-2--Seq2VCF.git`

`cd BVG-7003-Devoir-2--Seq2VCF`

### Overview of the Cloned Directories:

Place your input files in the following structure:

```bash
/project/
  ├── data/
  │   ├── <raw_data.fq.gz>      # Raw sequencing reads
  │   ├── barcodes.txt          # Barcode file for demultiplexing
  ├── refgenome/
  │   ├── reference.fa          # Reference genome in FASTA format
```

### Data Preparation Details:

- **Raw Data**:
  - File format: `*.fq.gz`
  - Location: `/data`
- **Barcodes**:
  - Tab-separated file where each line contains:
    - Barcode sequence
    - Sample name: Name followed by `*.fq` extension
- **Adapters**:
  -  Sequencing technology-specific adapter sequence(s) should be specified at the beginning of the script.
- **Reference Genome**:
  - FASTA format
  - Ensure the reference is indexed using `bwa index` and `samtools faidx`.


### Running Seq2VCF
To execute the Seq2VCF script, use the following command:

`python seq2vcf.py -i data/ -r reference_genome.fasta -b data/barcodes.txt -o results/`

# Seq2VCF Steps
The pipeline includes the following steps:

* **Step 1** Demultiplexing: Separates the sequencing data by sample using barcodes.

* **Step 2** Quality Control: Checks the quality of input data.

* **Step 3** Adapter trimming: Removing sequencing technology-specific adapter sequences from data.

* **Step 4** Alignment: Aligns sequences to the reference genome.

* **Step 5** Variant Calling: Identifies genetic variants.



# Seq2VCF Outputs

The pipeline will generate the following directories and files under the `/results` directory:

```bash
/results/
  ├── demultiplexed/          # Demultiplexed reads (matched and unmatched)
  ├── qc_reports/             # Quality control reports
  ├── trimmed/                # Adapter-trimmed reads
  ├── alignment/              # Sorted BAM files with updated headers
  ├── variants/               # VCF files (raw, filtered, and sorted)
```

# Supplementary Information
## Default Settings

The pipeline uses default parameters for alignment and variant calling, which can be adjusted in the configuration file.

## Potential Issues

Ensure all dependencies are correctly installed.
Check file paths and formats to avoid errors.
# Bugs
Report any bugs or issues on the GitHub repository's issues page.
