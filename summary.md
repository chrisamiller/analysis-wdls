# analysis-wdls: functional summary (reference notes)

Notes from a full scan done for quick reference later. They describe the repo at HEAD `d7f20c5`
(branch `readme`, Mar 23 2023; `main` last updated Mar 21 2023; 424 commits). If the repo has
moved on, check `git log` since then and update only the parts that changed.

## What this repo is

WDL 1.0 ports of the McDonnell Genome Institute (MGI) CWL pipelines (`genome/analysis-workflows`,
checked out locally at `../analysis-workflows`). The pipelines are meant to run on Cromwell, mostly
on GCP or Terra, and every tool runs in a Docker container (most are `mgibio/*`).

- `docs/common_errors.md` gives the last CWL commit known to be mirrored:
  `788bdc99c1d5b6ee7c431c3c011eb30d385c1370` (PR #1063, Apr 6 2022). The doc also covers
  out-of-disk errors, `bootDiskSizeGb` vs `local-disk`, missing secondaryFiles, and "Differences
  from CWL".
- `zip_wdls.sh` zips `definitions/` into `workflows.zip`, which is passed to Cromwell as imports.
- `example_data/` holds example input YAML for the pipelines, plus `subworkflows/` and `tools/`
  examples.

## Layout

```
definitions/
  *.wdl            26 top-level pipelines (plus types.wdl)
  subworkflows/    39
  tools/           120
  (185 .wdl files total)
docs/common_errors.md
example_data/
zip_wdls.sh
```

## Conventions and how WDL differs from the CWL originals

- CWL `Directory` inputs become zip files (`vep_cache_dir_zip`, `star_fusion_genome_dir_zip`, the
  AGFusion database zip, etc.) or `Array[File]`. The tool unzips them at runtime.
- Workflow inputs are prefixed with the workflow name in the input JSON/YAML.
- Typical runtime block: `preemptible: 1`, `maxRetries: 2`, and disk computed in WDL as
  `space_needed_gb` from input sizes.
- On GCP, Mutect2 and some other GATK tools set `GCS_OAUTH_TOKEN` from the metadata server.
- `definitions/types.wdl` structs:
  - `Sequence { File? bam; File? fastq1; File? fastq2 }`
  - `SequenceData { Sequence sequence; String? readgroup }`
  - `TrimmingOptions { File adapters; Int min_overlap }`
  - `LabelledFile { File file; String label }`
  - `Info`, `VepCustomAnnotation` (VEP `--custom` annotations; has a `gnomad_filter` flag)
  - `QCMetrics` (output bundle from the QC subworkflows)

## Top-level pipelines

| Pipeline | What it does / main calls |
|---|---|
| `alignment_exome` | `sequenceToBqsr` + `qcExome` |
| `alignment_wgs` | `sequenceToBqsr` + `qcWgs` |
| `alignment_exome_nonhuman` | `sequenceToBamNonhuman` (no BQSR) + `qcExomeNoVerifyBam` |
| `alignment_wgs_nonhuman` | `sequenceToBamNonhuman` + `qcWgsNonhuman` |
| `bisulfite` | `bamToTrimmedFastqAndBiscuitAlignments`, `mergeBams`, `biscuitPileup`, `bisulfiteVcf2bed`, `bedgraphToBigwig`, `bisulfiteQc` (a single tool), `bamToCram`, `indexCram` |
| `detect_variants` | Exome somatic calling: `mutect`, `strelkaAndPostProcessing`, `varscanPreAndPostProcessing`, `docmCle`, `combineVariants`, `docmAddVariants`, `vtDecompose`, `vep`, `filterVcf`, `vcfReadcount`, `variantsToTable`, `addVepFieldsToTable`. **Pindel is not called** (the CWL version calls it). |
| `detect_variants_wgs` | Same as above, but with `combineVariantsWgs` and `bamReadcount` + `vcfReadcountAnnotator` |
| `detect_variants_nonhuman` | No DoCM; uses `filterVcfNonhuman` |
| `downsample_and_recall` | downsample, `collectWgsMetrics`, a HaplotypeCaller iterator |
| `germline_exome` | `alignmentExome`, `intervalListExpand`, `germlineDetectVariants`, CRAM conversion |
| `germline_exome_gvcf`, `germline_wgs_gvcf` | alignment, `freemix` (pulls contamination from verifyBamID), HaplotypeCaller gVCF |
| `germline_exome_hla_typing` | `germlineExome` + OptiType + PHLAT |
| `germline_wgs` | germline detection + `singleSampleSvCallers`: Manta, smoove, CNVkit and CNVnator, merged with SURVIVOR and bcftools merge, then AnnotSV, blocklist filters and duphold. Adds disclaimer strings with `addStringAtLine`; the default `disclaimer_text` points at genome/analysis-workflows. |
| `immuno` (726 lines) | `rnaseqStarFusion` (RNA), `somaticExome`, `germlineExomeHlaTyping`; OptiType and PHLAT on the tumor CRAM; `phaseVcf`; `extractHlaAlleles` + `hlaConsensus` (reconciles clinical alleles); `intersectKnownVariants` (validated variants); `pvacseq` subworkflow (readcount and expression annotation); `pvacfuse` from the AGFusion zip; `generateFdaMetrics` (FDA tables 1–3 via fastqc, md5sum, samtools stats, generate_fda_tables). pVACtools 3.1.0. |
| `rnaseq` | HISAT2 alignment, merge, sort, markdup, StringTie, kallisto, `transcriptToGene`, `generateQcMetrics` (Picard RNA metrics), bigwig |
| `rnaseq_star_fusion` | `sequenceToTrimmedFastq`, `strandednessCheck`, STAR-Fusion (FusionInspector optional, `min_FFPM` 0.05), AGFusion, kallisto, StringTie, CRAM conversion |
| `rnaseq_star_fusion_with_xenosplit` | STAR against the graft and host genomes, Xenosplit, then realign the graft reads |
| `somatic_exome` | alignment and QC for tumor and normal, `detectVariants`, CNVkit, Manta, somalier concordance, CRAM conversion |
| `somatic_exome_cle` | `alignmentExome` ×2, `detectVariants`, concordance, disclaimers |
| `somatic_exome_nonhuman` | nonhuman version of somatic_exome |
| `somatic_wgs` | `qcWgs`, `detectVariantsWgs`, CNVkit, Manta, concordance |
| `tumor_only_detect_variants` | `varscanGermline`, `docmGermline`, `germlineCombineVariants`, decompose, VEP, coding filter, AF filter, hard filter, bam-readcount, tables |
| `tumor_only_exome`, `tumor_only_wgs` | alignment + QC + `tumor_only_detect_variants` |

## Subworkflows and tools found only here (not in CWL)

Checked against CWL `5fda2d9` (Jun 2024, current upstream). CWL added its own `generate_fda_metrics`,
`agfusion`, `aligned_seq_fda_stats`, `fastqc`, `generate_fda_tables`, `md5sum` and
`unaligned_seq_fda_stats` in 2022, so those are no longer WDL-only.

- Subworkflows: `generate_fda_metrics_for_bam_or_fastqs` (WDL's per-sample helper; CWL inlines this),
  `sequence_to_bam_nonhuman`, `vcf_readcount`.
- Tools: `bisulfite_qc` (one tool in place of four CWL QC tools), `echo_file`, `freemix`, `phlat`.

## Key implementation details

- **Alignment** (`tools/sequence_align_and_tag.wdl`): `bwa-mem2 mem -K 100000000 -Y`, piped to
  `samblaster -a --addMateTags`, then samtools. Optional flexbar adapter trimming. 27 cores, 76 GB.
  (The CWL version uses `bwa mem` with `mgibio/alignment_helper-cwl:1.1.0`.)
- **Mark duplicates**: sambamba 0.8.2. (CWL uses `mgibio/mark_duplicates-cwl:1.0.1`.)
- **BQSR** (`bqsr.wdl`): the workflow `doBqsr` with tasks `CreateSequenceGroupingTSV`, `bqsr`,
  `GatherBqsrReports`, `applyBqsr`, `GatherBamFiles`.
- **Mutect2**: GATK 4.2.3.0, then FilterMutectCalls.
- **VEP**: 105 (`mgibio/vep_helper-cwl:vep_105.0_v1`).
- **STAR-Fusion**: `mgibio/starfusion:pre-1.11.c-fefaf71`. `star_align_fusion` uses
  `trinityctat/starfusion:1.10.1`.
- **CNVkit**: `mgibio/cnvkit:0.9.9`.
- **pVACtools**: 3.1.0.
- **filter_vcf** includes `filterKnownVariants`, which uses bcftools annotate to add a `VALIDATED`
  tag.
- **Default filters in `detect_variants`**: gnomADe_AF max 0.001; mapq0 fraction 0.15; somatic LLR 5;
  min depth 1; VarScan `min_var_freq` 0.1, `min_cov` 8, p-value 0.99; `scatter_count` 50.

## Known bugs and loose ends (found during the scan, not yet fixed)

1. `definitions/tools/sequence_align_and_tag.wdl:70`: when trimming FASTQ input, flexbar gets
   `--reads $FASTQ2 --reads2 $FASTQ2`, so FASTQ1 is never used. The first should be `$FASTQ1`.
2. `definitions/tools/pvacseq.wdl:86` and `definitions/tools/pvacfuse.wdl:64`:
   `additional_report_columns` is passed as `-m`, which is the top-score-metric flag. It should be
   `-a`.
3. Docker image typos: `definitions/tools/filter_sv_vcf_depth.wdl` has `"mgibiobcftools-cwl:1.12"`
   (missing `/`), and `definitions/tools/filter_sv_vcf_read_support.wdl` has `"bcftools-cwl:1.12"`
   (missing `mgibio/`).
4. `immuno.wdl` imports `types.wdl` and marks the import `# !UnusedImport`.
5. Unused files: `definitions/tools/echo_file.wdl`, and `definitions/subworkflows/pindel.wdl`
   (defined but never wired into `detect_variants`).

## Relationship to the CWL repo

See `../analysis-workflows/summary.md` for the CWL side (now describing upstream `5fda2d9`, Jun
2024). In brief, the CWL repo has these things this repo lacks:

- UMI/duplex alignment (fgbio)
- the AML trio CLE assay
- ChIP-seq (HOMER)
- single-cell (cellranger)
- joint genotyping
- VCF evaluation (som.py/hap.py)
- the `*_gathered` output-organization pipelines
- somatic WGS for nonhuman samples
- Pindel inside `detect_variants`

Several of these are unused even in CWL. In the other direction, this repo has PHLAT (and an
OptiType + PHLAT `hlaConsensus`), bwa-mem2, VEP 105, CNVkit 0.9.9 and sambamba markdup. CWL immuno
now also uses STAR-Fusion, pVACfuse, AGFusion and FDA metrics, so those are shared.

### Upstream CWL changes after the mirror point (`788bdc9`) not yet ported

67 CWL commits have landed since `788bdc9`. Most were ported already (`hla_source_mode`, FDA
metrics per sequence, mapq0-filter v0.5.4, `blastp_db`, `tumor_purity`, `mgibio/cle:v1.4.2`). These
were not:

- PR #1064: `docm_germline` should bgzip, index and `vt decompose` before `singleSampleDocmFilter`
  (`definitions/subworkflows/docm_germline.wdl` filters the raw HaplotypeCaller VCF).
- PR #1067: flexbar output names should be prefixed with the reads1 basename
  (`definitions/tools/trim_fastq.wdl:27` uses a fixed `--target trimmed_read`).
- PR #1069: Mutect2 tumor-only mode (`definitions/tools/mutect.wdl` requires `normal_bam`).
- PR #1083: pVACtools 3.1.0 to 3.1.1 (`griffithlab/pvactools:3.1.0` here).
- PR #1088: vt image `quay.io/biocontainers/vt:0.57721--h064f3d2_11` (here: `--hf74b74d_1`).
