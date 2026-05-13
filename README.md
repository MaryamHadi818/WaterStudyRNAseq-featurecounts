# WaterStudyRNAseq-featurecounts

PBS scripts and Python utilities for read counting with featureCounts (Subread), including strand-specificity testing and parameter benchmarking.

## Project context
WaterStudyRNAseq — *Metrosideros polymorpha* var. *incana*, 72 samples, cherry-creek HPC (NSCEE).

## Reference annotation
```
/storage/stacylab/WaterStudyRNAseq/star_genome_dir/Metrosideros_polymrpha_incana.scaffolded.gff
```

## Repository structure

```
WaterStudyRNAseq-featurecounts/
├── strand_testing_featurecounts.pbs   # Strand orientation test (s0/s1/s2) on S10
├── combinefeaturecounts.pbs           # PBS wrapper to run combine_featurecounts.py
├── combine_featurecounts.py           # Merge per-sample count tables into one matrix
└── parameter_tests/                   # Exploratory featureCounts parameter runs on S10
    ├── test.pbs                       # Baseline: -s 2 -p -t exon -g gene_id
    ├── test_exon.pbs                  # Add -O (overlap), switch to -g ID
    ├── test_exon_withM.pbs            # Add -M (multi-mapping)
    └── test_exon_withMfraction.pbs    # Add --fraction to -M
```

## Script details

### Production scripts

| File | Description |
|------|-------------|
| `strand_testing_featurecounts.pbs` | Runs featureCounts with `-s 0`, `-s 1`, and `-s 2` on sample S10 to determine library strand orientation. Uses `-M --fraction -p -O -t exon,mRNA,CDS,...`. |
| `combinefeaturecounts.pbs` | PBS job that activates `myenv` and calls `combine_featurecounts.py`. |
| `combine_featurecounts.py` | Merges all `*_featurecounts_updatedAlignmentcorrect.txt` files in the count directory into a single `combined_featurecounts.csv` gene × sample matrix. |

### Parameter tests (`parameter_tests/`)

These were run on S10 only to select the final featureCounts flags. The progression:

| File | Key flags | Notes |
|------|-----------|-------|
| `test.pbs` | `-s 2 -p -t exon -g gene_id` | Baseline, no overlap |
| `test_exon.pbs` | `-s 2 -p -O -t exon -g ID` | Allow reads overlapping multiple features |
| `test_exon_withM.pbs` | `-s 2 -M -p -O -t exon -g ID` | Count multi-mapping reads |
| `test_exon_withMfraction.pbs` | `-s 2 -M --fraction -p -O -t exon -g ID` | Fractional counting for multi-mappers |

> **Final choice:** see `strand_testing_featurecounts.pbs` for the flags adopted in production.

## Input / Output

**Input BAMs:**
```
/storage/stacylab/WaterStudyRNAseq/star_alignment_results/{sample}.Aligned.sortedByCoord.out.bam
```

**Count tables:**
```
/storage/stacylab/WaterStudyRNAseq/readCounts/
/storage/stacylab/WaterStudyRNAseq/featurecountfinal/
```

**Combined matrix:**
```
/storage/stacylab/WaterStudyRNAseq/featurecountfinal/combined_featurecounts.csv
```

## Usage

```bash
# 1. Test strand specificity
qsub strand_testing_featurecounts.pbs

# 2. Run full featureCounts (production job — add your own PBS script pointing to all 72 BAMs)

# 3. Combine count tables
qsub combinefeaturecounts.pbs
# or locally:
python3 combine_featurecounts.py
```

## Dependencies
- featureCounts / Subread (via `conda activate myenv`)
- Python 3, pandas
