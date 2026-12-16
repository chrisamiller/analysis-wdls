# Adversarial review: analysis-wdls

This is a static read of the major pipelines, updated to `e94cb92` (Nov 20 2026). The first pass
was at `d7f20c5`. I did not execute anything.

- **CONFIRMED** means the code as written does the wrong thing, or fails.
- **VERIFY** means the code is likely wrong but depends on tool or container behavior I could not check.
- **NEW** marks a finding in code added or changed since `d7f20c5`.

Line numbers refer to files under `definitions/`.

---

## Fixed since `d7f20c5`

- **CLE filter never ran.** `tools/filter_vcf_cle.wdl` now passes `"filter"`/`"0"`, and
  `subworkflows/filter_vcf.wdl` skips the task when it's off. (The parts that are still open are in #8.)
- **gnomAD AF filter dropped variants.** `tools/filter_vcf_custom_allele_freq.wdl` now uses
  `filter_vep --soft_filter` and rewrites the result to a `gnomade_af_<thresh>` FILTER tag.
- **Docker typos** in `filter_sv_vcf_depth` and `filter_sv_vcf_read_support`: both are now `mgibio/bcftools-cwl:1.12`.
- **pVACfuse `lbast` path:** removed. pVACtools 7 uses `--peptide-fasta` instead of `blastp_db`.
- **`validated_variants_tbi`** is now passed through in `detect_variants`. Known-variant
  annotation (`annotate_known_variants.wdl`) only runs when `validated_variants` is defined, so the
  sibling-`.tbi` `cp` (`:34`) is now effectively unreachable.
- **Varscan threshold mismatch:** `varscan_min_var_freq` now defaults to 0.05 at the tool level, so it matches `somatic_exome`.
- **Mutect disk sizing:** the BAMs are now localized (`localization_optional: false`), so sizing the disk at 2× the BAM is now justified. (There's a new cost problem, though: see #12.)

---

## Critical: wrong results or a hard failure

1. **`addStringAtLine` produces an empty file.** At `tools/add_string_at_line.wdl:21`, awk is given no input file (`input_file` is never referenced), so it reads stdin. Every disclaimed TSV in `germline_wgs` (5 calls) and `somatic_exome_cle` (2 calls) comes out empty, or the step hangs. **CONFIRMED, unchanged.**

2. **`addStringAtLineBgzipped` never writes its output.** At `tools/add_string_at_line_bgzipped.wdl:22`, bgzip writes to stdout with no `> ~{output_name}`, so the declared output file doesn't exist and the task fails. This affects every disclaimed VCF in `germline_wgs` and `somatic_exome_cle`. **CONFIRMED, unchanged.**

3. **`bcftoolsMerge` passes booleans as input files.** At `tools/bcftools_merge.wdl:24,26`, `--force-samples ~{force_merge}` renders as `--force-samples true`, and the same happens with `--missing-to-ref`. Both are no-argument flags, so `true` and `false` become positional VCF paths, and the `germline_wgs` SV merge fails. **CONFIRMED, unchanged.**

4. **Adapter trimming drops R1.** At `tools/sequence_align_and_tag.wdl:70`, flexbar gets `--reads $FASTQ2 --reads2 $FASTQ2`. **CONFIRMED, unchanged.**

5. **pVACseq/pVACfuse pass `additional_report_columns` as `-m`.** At `tools/pvacseq.wdl:123` and `tools/pvacfuse.wdl:95`, `-m` is `--top-score-metric`. Setting `additional_report_columns` either errors or overrides `top_score_metric` (`:120` and `:90`, which also emit `-m`). It should be `-a`, which the new `tools/pvacsplice.wdl:244` already gets right. **CONFIRMED, still open.**

6. **NEW: pVACseq `--reference-scores-path` is misspelled.** At `tools/pvacseq.wdl:146`, the path is `/tmp/pvaseq/reference_scores`, but the zip is extracted to `/tmp/pvacseq/reference_scores` (`:93`). With `reference_scores_zip` set (and `use_normalized_percentiles`), pVACseq gets a path that doesn't exist. **CONFIRMED.**

7. **NEW: fpFilter flag spelling is inconsistent.** At `tools/fp_filter.wdl:40-41`, the task emits `--max-mm-qualsum-diff` (dashes) but `--max_var_mm_qualsum` (underscores). fpfilter.pl uses dashed long options, so setting `max_var_mm_qualsum` probably fails with "Unknown option". This is reachable from `immuno` and all the `somatic_exome*` pipelines. **VERIFY** against `fpfilter.pl --help` in the image.

## High: likely failures or silent misbehavior

8. **CLE filtering is still off by default, with edge cases.** The logic is fixed, but `somatic_exome_cle.wdl:71` still defaults `cle_vcf_filter = false`, so the CLE pipeline doesn't apply the CLE filter unless the user asks for it. At `tools/filter_vcf_cle.wdl:76`, `/;set=(\S+?);/` still misses `set=` when it is the first or last INFO key; the record then has an undef caller and stays unfiltered.

9. **NEW: the reference-scores unzip breaks the pVAC TMPDIR link.** In `tools/pvacseq.wdl:93-99` and `tools/pvacfuse.wdl` (same pattern before `:70`):
   - `mkdir -p /tmp/pvacXXX/reference_scores` runs **before** `ln -s "$TMPDIR" /tmp/pvacXXX`.
   - Because `/tmp/pvacXXX` already exists as a directory, `ln -s` creates a link *inside* it, and `export TMPDIR=/tmp/pvacXXX` then points to the boot disk rather than the sized working disk.
   - The unzipped scores also go on the boot disk, while `space_needed_gb` sizes the local disk for them.
   - Large runs can then fill the boot disk.

   Extract to a path under the working directory instead. **CONFIRMED** (logic). **VERIFY** whether it bites in practice.

10. **Mark duplicates runs on unsorted input.** The input is merged with `SORT_ORDER=unsorted`, then `sambamba markdup` runs at `tools/mark_duplicates_and_sort.wdl:28`. Multi-readgroup samples may get wrong duplicate marking. The "metrics" file is sambamba's stderr. The task requests 16 cpu but uses `-t 8`. **VERIFY, unchanged** (only the disk sizing changed).

11. **Sample names can mismatch across callers.** Mutect takes its sample names from the BAM `SM` tag, while Strelka and VarScan are renamed to the user-supplied names. If the two differ:
    - fpFilter on the Mutect VCF looks up a sample that doesn't exist.
    - CombineVariants emits 4 sample columns.

    **CONFIRMED** (as a fragility).

12. **Mutect2 has config gaps and a new cost regression:**
    - **NEW:** now that the BAMs are localized, **each of the 50 scatter shards downloads the full tumor and normal BAMs**. That is about 50× the BAM egress and localization time, and it also sets `bootDiskSizeGb` to the same full size (`tools/mutect.wdl:33`). The `GCS_OAUTH_TOKEN` block is now dead code. Consider going back to streaming with `localization_optional: true`, and dropping the boot-disk sizing.
    - `FilterMutectCalls` still runs per shard (`:55`), before merging.
    - There is still no PoN, germline resource, contamination model, or orientation model.
    - It still runs with 2 GB and `-Xmx1500m`.
    - There is still no tumor-only mode.

13. **fpFilter has no BAM index.** `tools/fp_filter.wdl` still has no `bam_bai` input, and the subworkflow's `bam_bai` is never passed. **VERIFY, unchanged.**

14. **bam_readcount mishandles multi-allelic sites.** The ALT loop still mutates `pos`/`ref` in place (`tools/bam_readcount.wdl:111`). That's safe only if the input was decomposed.
    - **NEW:** pVACsplice's RNA readcount (`pvacsplice.wdl:102`) doesn't pass the SplitNCigar/left-aligned `indel_counting_bam` that pVACseq uses (`pvacseq.wdl:108`). The same variant can therefore get different RNA indel counts and VAFs in the two reports.

15. **Bisulfite `tee >(gzip …)` race.** At `tools/bisulfite_vcf2bed.wdl:27-32`, `.bed.gz` may be truncated if the task exits before gzip flushes. **VERIFY, unchanged.**

16. **NEW: `immuno` no longer restricts pVACseq to validated variants.** `intersectKnownVariants` was removed, and pVACseq/pVACsplice now consume all of `somaticExome.final_filtered_vcf`. If `validated_variants` was meant to limit the neoantigen calls (the old behavior), this is a silent behavior change. **VERIFY** the intent.

## Medium: logic and config problems

17. **`detect_variants` naming:** `final_vcf` is still the unfiltered readcounted VCF, and `final_filtered_vcf` is the filtered one.
18. **Thresholds aren't exposed.** `somatic_exome` now exposes the varscan, fpFilter, LLR and gnomAD parameters, but still not the mapq0 threshold, min depth, or readcount BQ/MQ.
19. **BQSR is not restricted to intervals.** There is no `bqsr_intervals` (CWL defaults to chr1–22).
20. **RNA strandedness is advisory only.** `strandednessCheck` output (`rna.strand_info`) is still unused.
    - **NEW:** pVACsplice/regtools default `strand` to `unstranded` (`pvacsplice.wdl:100`, which maps to regtools `-s XS`), so a stranded library gives wrong junction strand assignment unless the user sets it.
    - `pvacsplice.wdl:43` documents `RF/FR/XS` as valid values, but the regtools map (`tools/regtools.wdl:85`) only has `first/second/unstranded`, so passing `RF` fails with a missing-key error.
21. **pVAC temp-dir collision on retry.** `ln -s "$TMPDIR" /tmp/pvac*` at `pvacseq.wdl:99`, `pvacfuse.wdl:70` and `pvacsplice.wdl:220` fails if the path exists. Use `ln -sfn`, or a per-task `mktemp -d`. Also see #9.
22. **Disclaimer text is not quoted safely.** `awk -v s="~{some_text}"` breaks on `"`, `\` or `$`.
23. **Pindel is still not called by `detect_variants`.**
24. **NEW: `filter_vcf_coding_variant.wdl:33` wraps `coding_filter` in single quotes**, so a `'` in the user string breaks the command. The default path still uses `--ontology`, which needs network access (this is documented in the file).
25. **NEW: the gnomAD soft-filter awk is fragile.** In `tools/filter_vcf_custom_allele_freq.wdl:90`, `gsub(/PASS;/, "")` also strips the substring from any FILTER name ending in `PASS`. There's no `set -e`, so a failed `filter_vep` still produces an output VCF. It also exposes 4 intermediate outputs.

## Low: cleanup

26. **NEW: HLA-HD resource sizing.** `tools/hlahd_dna.wdl:22` sets `bootDiskSizeGb: 3*space_needed_gb`, where `space_needed_gb` is already 5× the CRAM size. For a 30 GB tumor CRAM that is a boot disk of about 480 GB, on top of a local disk of about 160 GB. The script also works in `/tmp`, which is on the boot disk, so one of the two disks is mostly wasted. The tumor HLA-HD call in `immuno` isn't used by `hlaConsensus` (only the germline call is).
27. **Resource sizing:** `sequence_align_and_tag` hardcodes 27 cpu and 76 GB. Several tasks request more cpu than they use.
28. **Leftovers:**
    - a trailing `\` at the end of the `filter_vcf_somatic_llr.wdl` command
    - an unused `echo_file.wdl`
    - a dangling `\` after the optional reference-scores line in pvacseq/pvacfuse (harmless, because the next line is blank)
    - the misspelled input name `singecell_barcode` in regtools/pvacsplice/immuno (API, but worth fixing before it spreads)
29. **Unported upstream CWL fixes:**
    - #1064 (`docm_germline` decompose)
    - #1067 (unique flexbar names)
    - #1069 (Mutect tumor-only)
    - #1088 (vt image; still `--hf74b74d_1`)

    #1083 (pVACtools) is superseded by 7.1.2.

---

### Suggested priority

1. Fix #1–4 first. They are one-line changes that have been open since the first review, and they break CLE disclaimers, the germline WGS SV merge, and trimmed-FASTQ alignment.
2. Then fix #5–7. These are pVACtools and fpFilter flag errors: one character each, and they hit `immuno` directly.
3. Then decide on #12 (Mutect localization cost) and #16 (the validated-variant intent).
