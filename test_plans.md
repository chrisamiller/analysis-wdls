# Test plan: per-tool test suite for `definitions/tools/`

## Context

CI (`.github/workflows/verify.yaml`) only runs `miniwdl check`, so it catches syntax and type errors
but never executes a command block. review.md lists several tools that pass `miniwdl check` but fail,
or produce wrong output, as soon as they run:
- `add_string_at_line` produces empty output
- `add_string_at_line_bgzipped` never writes its output
- `bcftools_merge` passes booleans as file paths
- flexbar is given FASTQ2 twice
- pVAC passes `-m` where it should pass `-a`
- pVACseq has the `/tmp/pvaseq` typo
- fpFilter mixes underscore and dash flag spellings

The goal is a fast suite that runs each of the 126 tools once or twice on tiny data, through the
**input combinations the pipelines actually use**. It checks that each tool runs and that its
outputs are present and plausible. It does not validate pipelines end to end.

Scope rules:
- Test only the options that some pipeline or subworkflow actually sets. Derive these from the call
  sites with a script (step 1 below), not by hand.
- Skip the tools that nothing references: `echo_file` and `intersect_known_variants`.
- Mark the known bugs as `xfail(strict=True)`. When someone fixes a bug, the test then flips to
  XPASS and fails, which reminds them to remove the marker.

## Recommended approach: pytest + miniwdl, running each task directly

**Why miniwdl:**
- `miniwdl run tools/foo.wdl --task fooTask -i inputs.json` runs a single task. That matters
  because 57 tools have no `workflow wf` wrapper, and miniwdl handles them with no extra files.
- It is already the CI dependency.
- It uses local Docker, needs no server, and caches call results.
- It ignores Cromwell-only runtime keys (`preemptible`, `bootDiskSizeGb`, `localization_optional`).
- It clamps cpu/memory requests to the host, so `sequence_align_and_tag`'s request for 27 cpu and
  76 GB still runs on a CI runner. Check that `-Xmx` values hardcoded in commands don't OOM on tiny
  data.
- The GCS token blocks in `mutect`, `bam_to_cram`, `samtools_flagstat` and `varscan_somatic` are
  guarded by a metadata-server check, so they are harmless locally.

**Layout:**
```
tests/
  conftest.py            # fixtures: data dir, run_task() helper, output parsers
  run_task.py            # wraps `miniwdl run --task ... --dir <tmp> -i` and returns outputs.json as a dict
  data/
    build_test_data.sh   # one-time builder for the data bundle (see below); output goes to a GitHub release / GCS tarball
    manifest.json        # bundle version + sha256 of each file
    small/               # tiny text fixtures committed to git (<1 MB total)
  tools/
    test_<tool>.py       # one file per tool, or grouped by family (test_bcftools.py, test_picard.py, ...)
    inputs/<tool>.json   # input JSON templates with ${DATA} placeholders
  markers: tier1 (every PR), tier2 (nightly or manual), xfail_known_bug
```

**The `run_task(wdl, task, inputs)` helper:**
- Writes the inputs JSON and calls `miniwdl run`.
- Parses `outputs.json` and returns paths.
- On failure, attaches the task's stderr to the test report.

**Assertion helpers** (pysam / cyvcf2 / plain Python):
- `vcf_records(path)` returns a record count, the sample names, and the set of FILTER values.
  It also checks the file is bgzipped and indexed when it should be.
- `bam_ok(path)` runs `quickcheck`, returns the read count, and checks the sort order and the read
  groups.
- `tsv_header(path)` and `nonempty(path)`.
- `picard_metrics(path)` parses the first metrics row.

**Assertion depth, per tool:** each test makes 2 to 4 checks that would catch a regression.
Examples:
- `filter_vcf_mapq0`: the record count is unchanged, and the expected FILTER tag appears at the
  seeded site.
- `add_string_at_line`: the output has one more line than the input, and the text is on line N.
- `bcftools_merge`: the output has samples from both inputs.
- `replace_vcf_sample_name`: the new sample name is in the header.

Avoid exact-match golden files except for deterministic text tools. Caller output varies between
versions.

**Data seeding:** choose the window so it contains a few known HCC1395 somatic SNVs and one indel
(from the SEQC2 truth set, or from the existing HCC1395 example outputs). Then the somatic callers,
the filters, DoCM and readcount all have at least one real site to act on. Commit a tiny
hand-written DoCM VCF that lists those sites.

## Test data bundle: what was built (`test_inputs/`)

**Design decision: truncated real chromosomes.** The whole reference is `chr17:1-8,500,000` (it
contains TP53), written as contig `chr17` with length 8,500,000. Cutting from position 1 keeps the
GRCh38 coordinates, so real BAMs, VCFs, GTF records and interval lists only need a region subset
plus a reheader with the mini dict. The HLA BAMs are the one exception: they cover the chr6 HLA
region and keep the full GRCh38 header.

**How it is built.** Two idempotent scripts write into `test_inputs/` at the repo root (not
`definitions/`, which `zip_wdls.sh` zips). `test_inputs/` is gitignored.

- `tests/data/build_stage_a.sh` reads two read-only source directories (a GRCh38/Ensembl 105
  reference bundle and one HCC1395 / HCC1395_BL somatic exome run). It needs `/storage1`, so the
  user runs it. It takes about 3 minutes.
- `tests/data/build_stage_b.sh` is local only. It builds the aligner indexes in Docker, derives the
  CRAMs, FASTQs and subsets, simulates the bisulfite reads, writes the hand-crafted fixtures, and
  writes `manifest.json` (sha256 and size of every file).
- `tests/data/check_inputs.py` checks the bundle: every manifest file exists with its recorded
  size, BAMs and CRAMs pass `samtools quickcheck`, VCF contigs are within the mini dict, and the
  total is under budget. It currently passes.

**Size:** 142 files, 474 MB. That is over the original 300 MB target. Most of it is
`bam/` (165 MB, five BAM variants), `ref/` (114 MB, three aligner indexes) and the HLA BAMs
(71 MB). Downsampling `tumor.bam` / `normal.bam` would be the first place to save space.

Sample names: tumor `H_NJ-HCC1395-HCC1395`, normal `H_NJ-HCC1395-HCC1395_BL`.

Origin key: **source** = clipped from real data; **derived** = computed from a source file;
**built** = an index built locally; **simulated** = synthetic reads; **hand-crafted** = synthetic
records or text; **missing** = not available yet.

| # | Input | Status | Files in `test_inputs/` | Origin |
|---|---|---|---|---|
| R1 | Reference FASTA + `.fai` + `.dict` | ✅ done | `ref/mini.fa`, `.fai`, `mini.dict`, `mini.sizes` | source |
| R2 | bwa-mem2 index | ✅ done | `ref/bwamem2/mini.fa` + `.0123 .amb .ann .bwt.2bit.64 .pac`, empty `.alt` | built |
| R3 | HISAT2 index | ✅ done | `ref/hisat2/mini` (empty prefix file) + `mini.1-8.ht2` | built |
| R4 | GTF subset, refFlat, ribosomal interval_list | ✅ done | `annotation/mini.gtf` (Ensembl 105), `transcripts.txt`, `refFlat.txt`, `ribo.interval_list` | source |
| R5 | cDNA FASTA, kallisto index, transcript-to-gene table | ✅ done | `annotation/cdna_mini.fa`, `kallisto_mini.idx`, `transcriptToGene.tsv` | source + built |
| R6 | Biscuit index | ✅ done | `ref/biscuit/mini.fa` + `.bis.* .dau.* .par.*` | built |
| R7 | Mini VEP cache + synonyms | ❌ missing (VEP deferred) | only `annotation/synonyms.tsv` | — |
| R8 | Intervals | 🟡 partial | `intervals/{baits,targets,acmg,clinvar}.interval_list`, `cnvkit_{target,antitarget}.bed`, `region.bed`, `tp53.bed`. Missing: `call_regions.bed.gz` and a CNVkit `access.bed` (both easy to derive from `region.bed`) | source |
| D1 | Tumor/normal exome BAM + BAI | ✅ done | `bam/tumor.bam` (601,544 reads), `bam/normal.bam` (570,098), `bam/tumor_small.bam` (199,732) | source |
| D2 | CRAM, queryname-sorted and unaligned BAMs | ✅ done | `bam/{tumor,normal}.cram` + `.crai`, `tumor_small.namesorted.bam`, `tumor_small.unaligned.bam` | derived |
| D3 | Paired FASTQs + adapters | ✅ done | `bam/tumor_R{1,2}.fastq.gz` (~100k pairs), `misc/adapters.fa` | derived |
| D4 | RNA FASTQs + HISAT2 RNA BAM | ✅ done | `rna/rna.bam` (401,100 reads, real HCC1395 RNA), `rna/rna_R{1,2}.fastq.gz` | source + derived |
| D5 | Bisulfite FASTQs | ✅ done | `bisulfite/bs_R{1,2}.fastq.gz` (20k directional pairs over chr17:7-8 Mb, made with `tests/data/simulate_bisulfite.py` instead of Sherman) | simulated |
| V1 | Somatic caller VCFs | ✅ done | `vcf/{mutect,strelka,varscan,pindel}_{full,filtered}.vcf.gz`, `docm_filtered_variants` (0 records); taken from the real run, not bootstrapped | source |
| V2 | VEP-annotated + readcount-annotated VCF | 🟡 partial | `vcf/annotated.bam_readcount.vcf.gz`, `annotated_filtered.vcf.gz` (15 records each, with CSQ), `readcount/*.tsv`, `readcount/variants.annotated.tsv`. The pVAC plugin fields (Frameshift/Wildtype) are not checked | source |
| V3 | Germline VCF/gVCF, phased VCF | ❌ missing | Planned as a session fixture in the suite: `gatk_haplotype_caller` → `read_backed_phasing` / `vt_decompose` | — |
| V4 | Resource VCFs | 🟡 partial | `known/dbsnp` (216,801), `mills` (4,541), `known_indels` (6,801), `omni_sites` (1,525), `docm` (8), `gnomad_common_snps.vcf` (404; the source had no header, so Stage B adds a minimal one). `known/gnomad_exome.vcf.gz` has **0 records** (the source probably uses `17` contig names); Stage A now has a rename fallback, but it needs a rerun | source |
| V5 | SV VCFs + blocklist | 🟡 partial | Manta `vcf/{somaticSV (0), diploidSV (6), candidateSV (120), candidateSmallIndels (105)}`; `sv/{smoove,cnvnator,cnvkit}_like.vcf.gz` and `sv/blocklist.bedpe`. No duphold-annotated VCF (`DHFFC`/`DHBFC`) | source + hand-crafted |
| C1 | CNVkit reference + outputs | ✅ done | `cnvkit/reference.cnn`, `tumor.bam.{targetcoverage,antitargetcoverage}.cnn`, `.cnr`, `.cns` | source |
| P1 | pVAC inputs | ❌ mostly missing | only `hla/alleles_classI.txt`. Missing: phased proximal VCF (comes from V3), AGFusion output zip, peptide FASTA, `reference_scores_zip`, aggregated report TSV | — |
| H1 | HLA typing results + BAMs | 🟡 partial | real `hla/optitype_{tumor,normal}_result.tsv` and `phlat_{tumor,normal}_HLA.sum`; **synthetic** `hla/hlahd_synthetic_final.result.txt`; `hla/{tumor,normal}_hla.bam` (chr6 HLA region, full GRCh38 header). No real HLA-HD run, and no chr6 reference for the HLA BAMs | source + hand-crafted |
| T1 | Text fixtures | ✅ done | `text/table.tsv`, `lines_a.txt`, `lines_b.txt`, `disclaimer.txt` | hand-crafted |
| X1 | STAR genome, CTAT lib, AGFusion DB, xenosplit graft/host | ❌ missing | — | — |

**Totals:** 23 input groups. 14 are done, 5 are partial and 4 are missing (R7, V3, P1, X1).

**Still needed, in rough order of payoff:**

1. **V3 (germline VCFs):** bootstrap in-suite with HaplotypeCaller on `tp53.bed`. This unblocks
   `select_variants`, `germline_combine_variants`, `read_backed_phasing`, `left_align_indels`,
   `picard_merge_vcfs`, `sort_vcf` and the phased VCF for P1.
2. **gnomAD exome records (V4):** delete `test_inputs/known/gnomad_exome.vcf.gz*` and rerun
   Stage A.
3. **R8 extras:** derive `call_regions.bed.gz` + `.tbi` and a CNVkit `access.bed` from
   `region.bed` in Stage B.
4. **R7 (VEP cache):** the source cache is Ensembl 105, but the repo's VEP image is 113. Either
   pass `ensembl_version=105`, or get a 113 cache. Deferred at the user's request. pVACseq and
   pVACsplice also depend on it.
5. **P1 (pVAC):** hand-craft a peptide FASTA, an AGFusion output zip and an aggregated report.
6. **X1 (STAR / STAR-Fusion / AGFusion):** build a STAR genome on the mini reference
   (`--genomeSAindexNbases 10`). The CTAT lib has no small version, so the realistic option is to
   run tier 2 against the full lib on a machine that has it.
7. **Bisulfite `QCannotation`, a real HLA-HD result, a duphold-annotated SV VCF, and a mouse
   reference for xenosplit.**

## Test coverage status (first pass)

The suite is in `tests/`: `pytest.ini`, `tests/helpers.py`, `tests/conftest.py`, the 12
`tests/tools/test_<family>.py` files, their `inputs/*.json` templates and `fixtures/`, and
`tests/README.md`. All 126 tools are accounted for, in 130 collected tests.

| Status | Tests | Notes |
|---|---|---|
| Real tests | ~107 | |
| Skipped, missing input | 14 | VEP / pVACseq / pVACfuse / pVACsplice (4); STAR / STAR-Fusion / AGFusion (3); OptiType / PHLAT / HLA-HD, which need a chr6 reference for the HLA BAMs (3); xenosplit (1); `bisulfite_qc`, which needs `QCannotation` (1); `echo_file` and `intersect_known_variants`, which no workflow uses (2) |
| xfail, strict (known bugs from `review.md`) | 5 | `sequence_align_and_tag:70` (flexbar R1), `fp_filter:41`, `bcftools_merge:24,26`, `add_string_at_line:21`, `add_string_at_line_bgzipped:22` |
| xfail, non-strict (new bugs found by the tests) | 4 | See below |

**Smoke run:** about 50 tests on an arm64 Mac, with Docker running amd64 images under emulation.
About 39 passed, and the expected xfails xfailed. The one failure is `vcf_expression_annotator`:
polars in `griffithlab/vatools:6.0.1` needs AVX, which the emulation lacks ("Illegal
instruction"). It should pass on x86.

**New bugs found:**

1. `tools/varscan_process_somatic.wdl:22`: `{max_normal_freq}` is missing its `~`, so the literal
   text is passed instead of the value.
2. `tools/gatk_haplotype_caller.wdl:40-42`: the `-z` test is inverted, so the contamination arg is
   set only when the file is empty. There is also a stray `}` in `$CONTAMINATION_FILE}`.
3. `tools/biscuit_align.wdl:5`: the index is a single `File`, so the `.bis.*` / `.dau.*` / `.par.*`
   siblings are not localized ("fail to locate the index files").
4. `tools/biscuit_pileup.wdl`, two problems:
   - It writes `out.vcf` but declares `output.vcf`.
   - It takes no BAM index, and `biscuit_markdup` doesn't make one, so the pileup is empty but
     exits 0.

Unverified: the docker tag in `add_string_at_line_bgzipped.wdl` (`samtools:1.11-h6270b1f_0`) may
not exist.

**Machine limits:** some tasks hardcode a large Java heap: `-Xmx16g` in `sort_vcf`, `-Xmx8g` in
the GATK3 tools, `-Xmx38g` in `picard_merge_vcfs`. These may not start in a 4 GB Docker VM even
with miniwdl's memory cap. Run the full tier 1 on an x86 machine with at least 16 GB.

**Next for coverage:** run the full tier 1 on x86, then fill the input gaps listed above. The
germline bootstrap and gnomAD come first, then the VEP cache, which unblocks 4 skips.

## Tool tiers

- **Tier 1** (every PR; target under 20 min wall time per matrix shard): everything except the
  heavy tools below. This includes the GATK, Picard, samtools and bcftools tools, all callers on the
  mini window (Mutect with `scatter_count`-sized intervals, Strelka, VarScan, Manta, Pindel,
  smoove), VEP with the R7 mini cache, the VAtools, and all the text and Python tools.
- **Tier 2** (nightly or `workflow_dispatch`): tools that need a large database or a slow algorithm:
  - `pvacseq` / `pvacfuse` / `pvacsplice`: one allele, the MHCflurry or NetMHC algorithm only, and a
    handful of variants
  - `star_align_fusion`, `star_fusion_detect`, `agfusion`, `xenosplit`
  - `optitype_dna`, `phlat`, `hlahd_dna`: the chr6 HLA slice
  - `annotsv` (its bundled annotations)
  - `cnvnator`
  - `bam_to_bigwig`

  If a tier-2 tool can't run on tiny data at all, it gets a "runs and emits outputs" smoke test only.

## How to run it

- **Local (arm64 Mac):** most `mgibio/*` images are amd64-only, so they run under Rosetta/QEMU
  emulation. That works but is slow, and some Java and Perl tools crash under it. Use the local
  machine only for iterating on single tests (`pytest -k vep`).
- **CI (recommended):** GitHub Actions `ubuntu-latest` (x86).
  - Run a matrix of 6–8 shards, grouped by Docker image family (samtools/bcftools, GATK3, GATK4 +
    Picard, callers, VEP + VAtools, RNA, bisulfite, misc/text). Each shard then pulls only its own
    images and stays within the runner's disk.
  - Steps:
    1. `pip install miniwdl pytest pysam cyvcf2`.
    2. Download and cache the data bundle (`actions/cache` keyed on the `manifest.json` hash).
    3. `pytest -m tier1 -n auto` (pytest-xdist).
  - Before the pulls, free disk space (remove the preinstalled toolchains).
  - Keep the existing `miniwdl check` job.
- **Tier 2:** a scheduled workflow on a large runner, or the same pytest on a GCP VM. Give the user
  the commands to run themselves; never run `gcloud` from here.
- **Speed levers:**
  - miniwdl call cache (`MINIWDL__CALL_CACHE__GET/PUT=true`) for local reruns
  - one tiny data window
  - a cap of 1–2 tests per tool
  - parallel test execution, with miniwdl's own task concurrency set to 1 per test

### Alternatives, if pytest + miniwdl doesn't suit

- **pytest-wdl** (EliLillyCo) provides fixtures and data-file management for WDL tests. It is less
  actively maintained, and its support for running tasks directly is weaker.
- **pytest-workflow** defines each test as YAML: a command, plus expected files, md5s or "contains"
  checks. It works with any runner and is good for the simple tools, but it gets awkward for
  VCF-aware assertions.
- **Sprocket** (`sprocket run`, Rust, St. Jude) is a newer WDL engine with fast startup, and its
  test/lint tooling is still developing. It is a possible future replacement for the miniwdl
  runner, behind the same `run_task` helper.
- **Cromwell `run` mode** is the production engine, so it is the most faithful choice. But it is
  slow to start (about 30 s per test, JVM), and it can only run workflows, which would mean
  generating `wf` wrappers for the 57 bare tasks. It makes sense as a nightly cross-check of a few
  tools, not as the main runner.

## Implementation steps

1. Write `tests/scripts/extract_call_options.py`. It uses miniwdl's Python API (`WDL.load`) to walk
   every pipeline and subworkflow `call` and record which inputs each tool receives and with what
   literal values. The output is the test matrix: a tool, plus the option combinations actually
   used. This is what keeps the suite to "options that are really used".
2. Write `build_test_data.sh` (rows R1–X1 above). Run it once, upload the bundle, and commit
   `manifest.json` and the files in `small/`.
3. Write `conftest.py` and `run_task.py`, plus the assertion helpers.
4. Add tests family by family, starting with the tier-1 cheap tools and the known-bug xfails. Seed
   `inputs/*.json` from `example_data/tools/*.yml`, rewriting the `gs://` paths to `${DATA}`.
5. Add the CI workflow `.github/workflows/tool-tests.yaml` (the tier-1 matrix) and
   `tool-tests-nightly.yaml` (tier 2). Committing these is fine; **do not push** without approval.
6. Optionally add a README section on running a single tool test.

## Critical files

- New: `tests/**`, `.github/workflows/tool-tests*.yaml`
- Read and reuse:
  - `example_data/tools/*.yml` and `example_data/subworkflows/*`: input templates
  - `.github/workflows/verify.yaml`: the existing miniwdl setup
  - `definitions/subworkflows/*.wdl` and `definitions/*.wdl`: the source of the used options
  - `review.md`: the list of xfail tests

## Verification

- `pytest -m tier1 tests/tools -k "add_string_at_line or bcftools_merge"`. These should report
  **XFAIL**, which shows the harness detects the review.md bugs. Patch one bug locally to confirm
  it flips to a strict XPASS failure, then revert.
- Run all of tier 1 on an x86 machine (CI) and record the wall time per shard; the target is 20 min
  or less. Every non-xfail tool passes, and coverage = tools tested / 124 referenced tools is
  reported at the end of the session (a small pytest plugin can list untested tools).
- Run tier 2 once manually and note which tools only get a smoke test.
