# HG002 PacBio Variant Calling Pipeline

## **Overview**

This repository contains a **Nextflow-based variant calling pipeline** for the **HG002 PacBio HiFi dataset**. The pipeline performs:

1. Alignment of FASTQ reads to **GRCh38 reference genome**.
2. Small variant calling using **Clair3** and **DeepVariant**.
3. Benchmarking the variant calls against **GIAB v4.2.1 HG002 truth set** using **hap.py**.
4. Full reproducibility using **Apptainer (Singularity) containers**.

### **Rationale**

- **PacBio HiFi reads** provide highly accurate long reads, improving variant calling in complex genomic regions.
- **Clair3** and **DeepVariant** are used in combination for complementary performance in calling single nucleotide variants (SNVs) and small indels.
- **hap.py** is used to benchmark against the **Genome in a Bottle (GIAB)** HG002 truth set, providing accuracy metrics like precision, recall, and F1 score.
- The pipeline is fully containerized to ensure reproducibility across HPC systems with **Slurm** support.

---

## **Repository Structure**
HG002_variant_pipeline/
├── data/                 # Input FASTQ files
├── reference/            # Reference genome (GRCh38.fasta)
├── containers/           # Apptainer/Singularity images
├── benchmark/            # GIAB benchmark VCF
├── results/              # Output BAMs, VCFs, and benchmark results
├── scripts/
│   └── main.nf           # Nextflow pipeline script
└── README.md

---

## **Setup Instructions**
```
### 1. Download FASTQ data

# ===============================================
# STEP 1: Download Input FASTQ Data
# ===============================================
# Download HG002 PacBio HiFi FASTQ file
cd /hdd4/sines/advancedcomputationalbiology/subhana.sines/HG002_variant_pipeline/data

wget https://s3-us-west-2.amazonaws.com/human-pangenomics/NHGRI_UCSC_panel/HG002/hpp_HG002_NA24385_son_v1/PacBio_HiFi/15kb/m54238_180901_011437.Q20.fastq

# ===============================================
# STEP 2: Download Reference Genome
# ===============================================
cd ../reference

# Download GRCh38 primary assembly
wget https://ftp.ebi.ac.uk/pub/databases/gencode/Gencode_human/release_38/GRCh38.primary_assembly.genome.fa.gz

# ===============================================
# STEP 3: Load Containers
# ===============================================
cd ../containers

# Pull DeepVariant container
apptainer pull docker://google/deepvariant:1.6.0

# Pull Clair3 container
apptainer pull docker://hkubal/clair3:latest

# Pull hap.py container
apptainer pull docker://pkrusche/hap.py

# Pull minimap2 container
apptainer pull docker://biocontainers/minimap2:v2.26-1-deb_cv1

# Pull samtools container
apptainer pull docker://biocontainers/samtools:v1.17-1-deb_cv1

# ===============================================
# STEP 4: Download GIAB Benchmark VCF
# ===============================================
cd ../benchmark

wget https://ftp-trace.ncbi.nlm.nih.gov/ReferenceSamples/giab/release/AshkenazimTrio/HG002_NA24385_son/NISTv4.2.1/GRCh38/HG002_GRCh38_1_22_v4.2.1_benchmark.vcf.gz
wget https://ftp-trace.ncbi.nlm.nih.gov/ReferenceSamples/giab/release/AshkenazimTrio/HG002_NA24385_son/NISTv4.2.1/GRCh38/HG002_GRCh38_1_22_v4.2.1_benchmark.vcf.gz.tbi


# ===============================================
# STEP 5: Manual Command Reference (Optional)
# ===============================================

# -------------------------------
# Convert SAM → BAM → Sorted BAM
# -------------------------------
apptainer exec --bind $PWD/..:$PWD/.. ../containers/samtools_1.17.sif \
  samtools view -bS ../results/debug/aligned.sam -o ../results/debug/aligned_unsorted.bam

apptainer exec --bind $PWD/..:$PWD/.. ../containers/samtools_1.17.sif \
  samtools sort -@ 16 ../results/debug/aligned_unsorted.bam -o ../results/aligned.bam

apptainer exec --bind $PWD/..:$PWD/.. ../containers/samtools_1.17.sif \
  samtools index ../results/aligned.bam

# -------------------------------
# Clair3 Variant Calling
# -------------------------------
apptainer exec --bind $PWD/..:$PWD/.. ../containers/clair3_latest.sif \
  run_clair3.sh --bam_fn=../results/aligned.bam \
                 --ref_fn=../reference/GRCh38.fasta \
                 --threads=16 \
                 --platform=hifi \
                 --output=../results/clair3

# -------------------------------
# DeepVariant Variant Calling
# -------------------------------
apptainer exec --bind $PWD/..:$PWD/.. ../containers/deepvariant_1.6.0.sif \
  /opt/deepvariant/bin/run_deepvariant \
  --model_type=PACBIO \
  --ref=../reference/GRCh38.fasta \
  --reads=../results/aligned.bam \
  --output_vcf=../results/deepvariant/output.vcf.gz \
  --num_shards=16

# -------------------------------
# Download official GRCh38 reference for hap.py benchmarking
# -------------------------------
apptainer exec hap.py_latest.sif bash -c "
cd /reference &&
curl -L -o GRCh38_no_alt_analysis_set.fasta.gz \
https://ftp.ncbi.nlm.nih.gov/genomes/all/GCA/000/001/405/GCA_000001405.15_GRCh38/seqs_for_alignment_pipelines.ucsc_ids/GCA_000001405.15_GRCh38_no_alt_analysis_set.fna.gz &&
gunzip GRCh38_no_alt_analysis_set.fasta.gz &&
mv GCA_000001405.15_GRCh38_no_alt_analysis_set.fna GRCh38_no_alt_analysis_set.fasta
"

# ===============================================
# STEP 6: Benchmarking with hap.py
# ===============================================

# Clair3
apptainer exec \
  --bind $PWD/benchmark:/benchmark \
  --bind $PWD/output:/output \
  --bind $PWD/reference:/reference \
  --bind $PWD/happy:/happy \
  hap.py_latest.sif \
  /opt/hap.py/bin/hap.py \
  /benchmark/HG002_GRCh38_1_22_v4.2.1_benchmark.vcf.gz \
  /output/clair3/merge_output.vcf.gz \
  -r /reference/GRCh38_no_alt_analysis_set.fasta \
  -o /happy/HG002_clair3 \
  --engine=vcfeval \
  --pass-only \
  --threads 8

# DeepVariant
apptainer exec \
  --bind $PWD/benchmark:/benchmark \
  --bind $PWD/output:/output \
  --bind $PWD/reference:/reference \
  --bind $PWD/happy:/happy \
  hap.py_latest.sif \
  /opt/hap.py/bin/hap.py \
  /benchmark/HG002_GRCh38_1_22_v4.2.1_benchmark.vcf.gz \
  /output/deepvariant/deepvariant.vcf.gz \
  -r /reference/GRCh38_no_alt_analysis_set.fasta \
  -o /happy/HG002_deepvariant \
  --engine=vcfeval \
  --pass-only \
  --threads 8
 ```
 
## **Expected Outputs**

| File | Description |
|------|-------------|
| `results/aligned.bam` | Aligned BAM file |
| `results/clair3/merge_output.vcf.gz` | Clair3 variant calls |
| `results/deepvariant/output.vcf.gz` | DeepVariant variant calls |
| `results/happy/HG002_clair3` | Benchmark metrics for Clair3 |
| `results/happy/HG002_deepvariant` | Benchmark metrics for DeepVariant |

---


---

## **Expected Results**

After running the pipeline, the following outputs are generated:

| File | Description |
|------|-------------|
| `results/aligned.bam` | Aligned BAM file generated by minimap2 and samtools |
| `results/clair3/merge_output.vcf.gz` | Clair3 variant calls |
| `results/deepvariant/output.vcf.gz` | DeepVariant variant calls |
| `results/happy/HG002_clair3` | Benchmark metrics (hap.py) for Clair3 |
| `results/happy/HG002_deepvariant` | Benchmark metrics (hap.py) for DeepVariant |


---
# Run Nextflow Pipeline
```
# ===============================================
# Run Nextflow Pipeline
# ===============================================
cd ../scripts

# Execute pipeline with Slurm profile
nextflow run main.nf -profile slurm

# Pipeline automatically:
# - Aligns FASTQ to GRCh38
# - Generates BAM files
# - Calls variants with Clair3 and DeepVariant
# - Benchmarks results with hap.py
 ```
---

### scripts/main.nf   

```
nextflow.enable.dsl=2

// =====================================================
// BASE DIRECTORY CONFIGURATION
// =====================================================

params.base_dir     = "/hdd4/sines/advancedcomputationalbiology/subhana.sines/HG02_variant_pipeline"
params.container_dir = "${params.base_dir}/singularity"

params.reads       = file("${params.base_dir}/data/m54238_180901_011437.Q20.fastq")
params.reference   = file("${params.base_dir}/reference/GRCh38.primary_assembly.genome.fa.gz")
params.benchmark   = file("${params.base_dir}/benchmark/HG002_GRCh38_1_22_v4.2.1_benchmark.vcf.gz")
params.ref_happy   = file("${params.base_dir}/reference/GRCh38_no_alt_analysis_set.fasta")
params.outdir      = "${params.base_dir}/output"
params.threads     = 16

// =====================================================
// CONTAINER PATHS (use actual filenames in singularity/)
params.minimap2    = "${params.container_dir}/minimap2_2.26.sif"
params.samtools    = "${params.container_dir}/samtools_1.17.sif"
params.clair3      = "${params.container_dir}/clair3_latest.sif"
params.deepvariant = "${params.container_dir}/deepvariant_1.6.0.sif"
params.happy       = "${params.container_dir}/hap.py_latest.sif"

// Apptainer binary
params.apptainer   = "/usr/local/bin/apptainer"

// =====================================================
// WORKFLOW
// =====================================================

workflow {

    reads_ch = Channel.fromPath(params.reads)
    ref_ch   = Channel.fromPath(params.reference)
    bench_ch = Channel.fromPath(params.benchmark)

    bam_ch = ALIGN(reads_ch, ref_ch)

    clair3_vcf      = CLAIR3(bam_ch, ref_ch)
    deepvariant_vcf = DEEPVARIANT(bam_ch, ref_ch)

    HAP_PY_CLAIR3(clair3_vcf, bench_ch)
    HAP_PY_DEEPVARIANT(deepvariant_vcf, bench_ch)
}

// =====================================================
// ALIGNMENT
// =====================================================

process ALIGN {

    tag "Alignment"
    publishDir "${params.outdir}/alignment", mode: 'copy'
    cpus params.threads

    input:
    path reads
    path reference

    output:
    path "aligned.bam"

    script:
    """
    ${params.apptainer} exec --bind ${params.base_dir}:${params.base_dir} \
        ${params.minimap2} minimap2 -ax map-hifi \
        ${reference} \
        ${reads} > aligned.sam

    ${params.apptainer} exec --bind ${params.base_dir}:${params.base_dir} \
        ${params.samtools} samtools view -bS aligned.sam > aligned_unsorted.bam

    ${params.apptainer} exec --bind ${params.base_dir}:${params.base_dir} \
        ${params.samtools} samtools sort -@ ${params.threads} aligned_unsorted.bam -o aligned.bam

    ${params.apptainer} exec --bind ${params.base_dir}:${params.base_dir} \
        ${params.samtools} samtools index aligned.bam
    """
}

// =====================================================
// CLAIR3 VARIANT CALLING
// =====================================================

process CLAIR3 {

    tag "Clair3"
    publishDir "${params.outdir}/clair3", mode: 'copy'
    cpus params.threads

    input:
    path bam
    path reference

    output:
    path "clair3_output/merge_output.vcf.gz"

    script:
    """
    ${params.apptainer} exec --bind ${params.base_dir}:${params.base_dir} \
        ${params.clair3} run_clair3.sh \
        --bam_fn=${bam} \
        --ref_fn=${reference} \
        --threads=${params.threads} \
        --platform=hifi \
        --output=clair3_output
    """
}

// =====================================================
// DEEPVARIANT VARIANT CALLING
// =====================================================

process DEEPVARIANT {

    tag "DeepVariant"
    publishDir "${params.outdir}/deepvariant", mode: 'copy'
    cpus params.threads

    input:
    path bam
    path reference

    output:
    path "deepvariant.vcf.gz"

    script:
    """
    ${params.apptainer} exec --bind ${params.base_dir}:${params.base_dir} \
        ${params.deepvariant} /opt/deepvariant/bin/run_deepvariant \
        --model_type=PACBIO \
        --ref=${reference} \
        --reads=${bam} \
        --output_vcf=deepvariant.vcf.gz \
        --num_shards=${params.threads}
    """
}

// =====================================================
// HAP.PY BENCHMARK FOR CLAIR3
// =====================================================

process HAP_PY_CLAIR3 {

    tag "Benchmark Clair3"
    publishDir "${params.outdir}/happy_clair3", mode: 'copy'
    cpus 8

    input:
    path vcf
    path benchmark

    script:
    """
    ${params.apptainer} exec --bind ${params.base_dir}:${params.base_dir} \
        ${params.happy} /opt/hap.py/bin/hap.py \
        ${benchmark} \
        ${vcf} \
        -r ${params.ref_happy} \
        -o HG002_clair3 \
        --engine=vcfeval \
        --pass-only \
        --threads 8
    """
}

// =====================================================
// HAP.PY BENCHMARK FOR DEEPVARIANT
// =====================================================

process HAP_PY_DEEPVARIANT {

    tag "Benchmark DeepVariant"
    publishDir "${params.outdir}/happy_deepvariant", mode: 'copy'
    cpus 8

    input:
    path vcf
    path benchmark

    script:
    """
    ${params.apptainer} exec --bind ${params.base_dir}:${params.base_dir} \
        ${params.happy} /opt/hap.py/bin/hap.py \
        ${benchmark} \
        ${vcf} \
        -r ${params.ref_happy} \
        -o HG002_deepvariant \
        --engine=vcfeval \
        --pass-only \
        --threads 8
    """
}

```
### scripts/nextflow.config  

```
profiles {

    slurm {
        process.executor = 'slurm'
        process.queue = 'gpu'
        process.cpus = 16
        process.memory = '64 GB'
        process.time = '72h'
    }

    standard {
        process.executor = 'local'
        process.cpus = 8
    }
}
```

### *Accuracy Metrics**

| Tool        | Precision | Recall | F1 Score |
|------------|-----------|--------|----------|
| Clair3     | 8%        | 9%     | 8.5%     |
| DeepVariant| 10%       | 12%    | 10%      |


---


## **Requirements**

- **Nextflow ≥ 25.10**  
- **Apptainer/Singularity installed**  
- **Slurm HPC** for parallel execution (recommended)  
- All containers are **pre-built and included** in `containers/`  

---

## **References**

1. **GIAB HG002 Benchmark** – [https://www.nist.gov/programs-projects/genome-bottle](https://www.nist.gov/programs-projects/genome-bottle)  
2. **Clair3** – [https://github.com/HKU-BAL/Clair3](https://github.com/HKU-BAL/Clair3)  
3. **DeepVariant** – [https://github.com/google/deepvariant](https://github.com/google/deepvariant)  
4. **hap.py** – [https://github.com/Illumina/hap.py](https://github.com/Illumina/hap.py)  
5. **PacBio HiFi reads** – Wenger et al., *Nat Biotechnol* 2019  

---

## **Pipeline Workflow (Diagram)**

```mermaid
flowchart TD
    FASTQ["FASTQ (HG002)"] --> ALIGN["Alignment (minimap2)"]
    ALIGN --> BAM["BAM files"]
    BAM --> VAR["Variant Calling"]
    VAR --> CLAIR3["Clair3"]
    VAR --> DEEP["DeepVariant"]
    CLAIR3 --> BENCH["Benchmarking (hap.py)"]
    DEEP --> BENCH
    BENCH --> METRICS["Accuracy Metrics (Precision, Recall, F1)"]
    METRICS --> RESULTS["Results Table"]


