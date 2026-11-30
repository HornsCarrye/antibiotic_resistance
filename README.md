# 🦠 Identification of Antibiotic Resistance Mechanisms in *E. coli*

## 📖 Overview
This repository contains a complete bioinformatics pipeline for analyzing whole-genome sequencing data of an **ampicillin-resistant *Escherichia coli*** strain. The goal of this project is to identify the specific genetic mutations responsible for antibiotic resistance, understand their biological mechanisms, and provide alternative treatment recommendations.

## 🧬 Pipeline Steps & Key Results

### 1. Quality Control & Trimming 🧹
*   **Tools:** FastQC, Trimmomatic
*   **Result:** Initial data contained 455,876 read pairs. After trimming low-quality ends (LEADING:20, TRAILING:20, SLIDINGWINDOW:10:20, MINLEN:20), **446,259 high-quality pairs** (97.89%) were retained for alignment.

### 2. Alignment to Reference 🧩
*   **Tools:** BWA-MEM, Samtools
*   **Result:** Reads were aligned to the *E. coli* K-12 reference genome (`GCF_000005845.2`). The alignment was exceptionally successful, with **99.87%** of reads mapping correctly to the reference.

### 3. Variant Calling (SNP Discovery) 🔍
*   **Tools:** Samtools mpileup, VarScan
*   **Result:** A total of **6 SNP variants** were identified (with a minimum variant frequency threshold of 0.5) in the resistant strain compared to the wild-type reference.

### 4. Functional Annotation & Key Findings 📝
*   **Tool:** SnpEff
*   **Result:** Annotation revealed three critical missense mutations that directly contribute to antibiotic resistance:
    1.  **`ftsI` (PBP3):** Mutation `p.Ala544Gly` — Alters the antibiotic's target site.
    2.  **`acrB`:** Mutation `p.Gln569Leu` — Enhances the active efflux pump (pumping the drug out).
    3.  **`envZ`:** Mutation `p.Val241Gly` — Likely reduces membrane permeability (prevents the drug from entering).

## 💊 Treatment Recommendations
Since ampicillin (a penicillin) is no longer effective due to these mutations, alternative antibiotics with different targets should be considered:
*   **Fluoroquinolones** (e.g., Ciprofloxacin) — Target DNA gyrase (replication).
*   **Aminoglycosides** (e.g., Gentamicin) — Target the 30S ribosome (protein synthesis).
*   **Tetracyclines** (e.g., Doxycycline) — Target the ribosome.

## 📂 Repository Structure
*   `raw_data/` — Input FASTQ files (ignored by Git due to size).
*   `reference/` — Reference genome FASTA and GFF files.
*   `results/` — Output files (VCFs, alignment stats).
*   `scripts/` — Bash scripts to run the pipeline.
*   `data/k12/` — SnpEff database configuration.

## 🛠️ Tools Used
*   FastQC (v0.11.9)
*   Trimmomatic (v0.39)
*   BWA (v0.7.17)
*   Samtools (v1.9)
*   VarScan (v2.3.9)
*   SnpEff (v5.0)

## 🚀 Reproducibility
To reproduce this analysis, ensure all tools are installed in your Conda environment. 
Then, run the pipeline steps:

```bash
# 1. Trim reads
trimmomatic PE -phred33 raw_data/amp_res_1.fastq.gz raw_data/amp_res_2.fastq.gz \
  raw_data/amp_res_1P.fq raw_data/amp_res_1U.fq raw_data/amp_res_2P.fq raw_data/amp_res_2U.fq \
  LEADING:20 TRAILING:20 SLIDINGWINDOW:10:20 MINLEN:20

# 2. Align to reference
bwa index reference/GCF_000005845.2_ASM584v2_genomic.fna
bwa mem reference/GCF_000005845.2_ASM584v2_genomic.fna raw_data/amp_res_1P.fq raw_data/amp_res_2P.fq > results/alignment.sam

# 3. Sort and index BAM
samtools view -S -b results/alignment.sam > results/alignment.bam
samtools sort results/alignment.bam -o results/alignment_sorted.bam
samtools index results/alignment_sorted.bam

# 4. Variant calling
samtools mpileup -f reference/GCF_000005845.2_ASM584v2_genomic.fna results/alignment_sorted.bam > results/my.mpileup
varscan mpileup2snp results/my.mpileup --min-var-freq 0.5 --variants --output-vcf 1 > results/VarScan_results.vcf

# 5. Annotation
snpEff ann k12 results/VarScan_results.vcf > results/VarScan_results_annotated.vcf
