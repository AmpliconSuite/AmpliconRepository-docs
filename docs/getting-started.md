# Adding Results to AmpliconRepository

Sharing and exploring focal amplification data on [AmpliconRepository.org](https://ampliconrepository.org) is designed to be straightforward.

## TL;DR: Package and upload your results

For **AmpliconArchitect (AA)** results produced by
[AmpliconSuite-pipeline](https://github.com/AmpliconSuite/AmpliconSuite-pipeline), run this from
the directory containing your results folder:

```bash
tar -czf my_project.tar.gz \
    --exclude='*.bam*' \
    --exclude='*.cram*' \
    --exclude='*.fastq*' \
    --exclude='*.fq*' \
    my_study/
```

The archive should include the pipeline's `_AA_results`, `_classification`, and
`_cnvkit_output` directories.

For **CoRAL** results, run AmpliconClassifier 2.0.0 or newer first, place each sample's
CNVkit `.cns` file in a `cnvkit_output/` subdirectory, and then package the study while
leaving out large intermediate files:

```bash
tar -czf my_project.tar.gz \
    --exclude='*.pickle' \
    --exclude='*.cnn' \
    --exclude='*.cnr' \
    --exclude='*-tmp.bed' \
    --exclude='models' \
    --exclude='*.bam*' \
    --exclude='*.cram*' \
    --exclude='*.fastq*' \
    --exclude='*.fq*' \
    my_study/
```

Upload the resulting `.tar.gz` through the AmpliconRepository project page. A `.zip`
archive is also accepted. The backend searches the full archive and aggregates all the
samples it discovers, so the files do not need to follow one rigid directory layout.

## 1. Generate focal amplification predictions

Data on AmpliconRepository typically comes from the **AmpliconSuite** ecosystem. The recommended workflow is to use [AmpliconSuite-pipeline](https://github.com/AmpliconSuite/AmpliconSuite-pipeline), which integrates:

* **Data Preparation** (CNV calling via CNVkit or other tools)
* **AmpliconArchitect (AA)** (Focal amplification reconstruction)
* **AmpliconClassifier (AC)** (Classification of amplicon types like ecDNA or BFB)

Once your pipeline runs are complete, you will have directories containing `_AA_results`, `_classification`, and `_cnvkit_output`.

**Long reads?** [CoRAL](https://github.com/AmpliconSuite/CoRAL) reconstructions are also accepted. Run
AmpliconClassifier (version 2.0.0 or newer) on your CoRAL output to produce the `_classification`
directory, then package as described in [CoRAL results](#coral-long-read-results) below.

## 2. Package your results

To upload data, you must package your results into one or more `.tar.gz` or `.zip` archives. When you upload these files, **the AmpliconRepository backend automatically discovers and aggregates your data.**

The backend is designed to be flexible: it walks your directory tree and identifies samples based on folder suffixes and the contents of your classification tables.

### Key Components
For the backend to correctly link your data, ensure the following components are present in your archive:

1.  **Authoritative Sample List:** The backend uses **`*_result_table.tsv`** files (produced by AmpliconClassifier) as the source of truth. It will include every sample listed in these tables that it can find matching data for.
2.  **Reconstructions:** Directories ending in **`_AA_results`** containing the AmpliconArchitect
    reconstructions. A **CoRAL** per-sample directory works too — it is recognized by the
    **`*_summary.txt`** / **`*_amplicon_summary.txt`** file it contains, so it does not need to be
    renamed to `_AA_results`.
3.  **Classification Data:** Directories or files containing the AmpliconClassifier classification outputs.
4.  **CNV Calls:** Directories ending in **`_cnvkit_output`** (or `_cnvkit_outputs`) containing the `.bed` files, or generally speaking any directory(s) containing the whole genome CNV call files named like [sample_name]_CNV_CALLS.bed

### Flexible Organizational Styles

The examples below show two convenient ways to organize a project, but neither layout is
required. The backend searches recursively for the required result files, so flatter,
more deeply nested, or otherwise less structured archives are also accepted.

*   **Per-Sample Organization:** Each sample has its own set of directories (e.g., `sample1_AA_results/`, `sample1_classification/`, etc.).
*   **Project-Wide Organization:** You can have a single, consolidated classification directory for the entire project, while keeping AA and CNVkit results in separate folders.
*   **Nested Folders:** The backend will recursively search through your archive, so you can group samples into subfolders (e.g., by cohort or batch).

### Example: Project-wide classifications

In this layout, AA and CNVkit results are grouped by cohort while the classification
results are collected in one project-level directory:

```text
my_study/
├── cohort_A/
│   ├── sample1_AA_results/
│   ├── sample1_cnvkit_output/
│   ├── sample2_AA_results/
│   └── sample2_cnvkit_output/
└── project_classification/      <-- Consolidated classifications
    ├── sample1_result_table.tsv
    ├── sample2_result_table.tsv
    └── ...
```

### Alternative: Results grouped by sample

Keeping every result directory alongside its sample is equally valid:

```text
my_study/
├── sample1/
│   ├── sample1_AA_results/
│   ├── sample1_classification/
│   │   └── sample1_result_table.tsv
│   └── sample1_cnvkit_output/
└── sample2/
    ├── sample2_AA_results/
    ├── sample2_classification/
    │   └── sample2_result_table.tsv
    └── sample2_cnvkit_output/
```

These are illustrative layouts, not templates that uploads must match. The required
components may be distributed elsewhere in the archive as long as the backend can
identify and associate them by sample name.

### How to create your archive
Package your results from the command line, running from *outside* your data directory.
**Important:** do **not** include original `.bam`, `.fastq`, or `.cram` files.

```bash
tar -czf my_project.tar.gz \
    --exclude='*.bam*' \
    --exclude='*.cram*' \
    --exclude='*.fastq*' \
    --exclude='*.fq*' \
    my_study/
```

Or, if you prefer `.zip`:

```bash
zip -rq my_project.zip my_study/ \
    -x '*.bam*' '*.cram*' '*.fastq*' '*.fq*'
```

### CoRAL (long-read) results

CoRAL output is packaged the same way, with two things to watch for.

**Directory layout.** CoRAL writes everything for a sample into one flat directory. Move the CNVkit segment file into a
`cnvkit_output/` subdirectory so the backend can find it — copy-number files sitting loose next to
the reconstructions are **not** picked up:

```text
SAMPLE/
├── SAMPLE_amplicon1_graph.txt
├── SAMPLE_amplicon1_cycles.txt
├── SAMPLE_amplicon1_graph.png       (and .pdf)
├── SAMPLE_amplicon1_cycles.png      (and .pdf)
├── SAMPLE_amplicon_summary.txt      <-- marks this as a results directory
├── SAMPLE_CNV_SEEDS.bed
├── SAMPLE_reconstruct.log
└── cnvkit_output/
    └── SAMPLE.cns                   <-- CNV calls
```

!!! note
    The backend converts the plain `.cns` into the `_CNV_CALLS.bed` it displays. The
    `.call.cns` and `.bintest.cns` files are not used, and `SAMPLE_cnvkit_output/` works
    just as well as a bare `cnvkit_output/`.

**Leave out the intermediates.** A finished CoRAL run keeps several large working files that AmpliconRepository never reads. Excluding
them can reduce an archive from **hundreds of MB to under 1 MB**:

| Pattern | What it is | Typical size |
|---|---|---|
| `*_chimeric_alignments.pickle` | cached chimeric alignments | 100s of MB |
| `*.cnn` | CNVkit target / antitarget coverage | 10s of MB |
| `*.cnr` | CNVkit per-bin copy ratios | 10s of MB |
| `*-tmp.bed` | CNVkit reference scratch files | 10s of MB |
| `models/` | Pyomo/Gurobi solver models and logs | varies |

```bash
tar -czf my_project.tar.gz \
    --exclude='*.pickle' \
    --exclude='*.cnn' \
    --exclude='*.cnr' \
    --exclude='*-tmp.bed' \
    --exclude='models' \
    --exclude='*.bam*' \
    --exclude='*.cram*' \
    --exclude='*.fastq*' \
    --exclude='*.fq*' \
    my_study/
```

Or with `zip`:

```bash
zip -rq my_project.zip my_study/ \
    -x '*.pickle' '*.cnn' '*.cnr' '*-tmp.bed' '*/models/*' \
       '*.bam*' '*.cram*' '*.fastq*' '*.fq*'
```

Keep the `_reconstruct.log` — it is compressed on the server and carries the CoRAL version. And
remember that AmpliconClassifier still has to be run on the CoRAL output: the resulting
`*_result_table.tsv` is what the backend uses as its list of samples.

## 3. Create or Update a Project

Once your archives are ready, head to [AmpliconRepository.org](https://ampliconrepository.org).

### Creating a New Project
1. **Log in** and select **"New Project"** from your account menu.
2. **Project Name & Alias:** Choose a descriptive name. You can also set a **Project Alias** (e.g., `my-study-2024`) to create a clean, shareable URL: `ampliconrepository.org/project/my-study-2024/`.
3. **Upload Archives:** You can select **multiple** `.tar.gz` files at once. The server will aggregate them into a single project automatically.
4. **Submit:** After clicking submit, you will be redirected to the project page. 

**Note:** Large projects are processed in the **background**. You can leave the page or close your browser; the project will update automatically once processing is complete.

### Updating or Adding Samples to a Project
You can update your project or add new data at any time by selecting **"Edit Project"** from the project page.

When adding data, you can choose from three modes:
*   **Append Samples (Add Data):** Use this to add new `.tar.gz` files to your existing project. The new samples will be aggregated alongside your current data. This is the standard way to grow a project as more samples are processed.
*   **Replace Project:** Use this to wipe all current samples and replace them entirely with the newly uploaded files.
*   **Re-aggregate:** Re-process the existing data on the server. This is useful if you want to apply new metadata (like sample renaming) to data that is already uploaded without re-uploading the archives.

**Steps to add samples:**
1. Navigate to your project page and click the **Edit (pencil icon)** button.
2. Under the **"Upload"** section, select your new `.tar.gz` or `.zip` archives.
3. Ensure the **"Append Samples"** mode is selected (this is usually the default).
4. Click **Submit**. The backend will process the new samples and add them to the project view once complete.


## 4. Add Metadata & Rename Samples

You can upload a metadata sheet (`.csv`, `.tsv`, or `.xlsx`, first worksheet)
with one row per sample. Add it on the **New Project** page, or later on the
project's edit page.

### What the sheet needs

* **`sample_name`** is the only required column. It holds each sample's name
  as the site shows it. Column order does not matter.
* **Every other column is optional**, and every column is kept exactly as you
  wrote it. Every cell is read as text, so `053` stays `053`.
* **Standard columns** are also read into the site's
  [standardized metadata](standardized-metadata.md), which search, the project
  summary and the downloads use. Some other common column names are read too
  (`biological_sex`, `age_in_years`, `primary_disease` and more); the check
  described below shows which of your columns were read. A column the site does
  not read is still stored, shown on the sample page and included in downloads.

The upload page lists every standard column with its accepted values, and
offers a template sheet with them as headers. In brief:

| Column | What to write |
| --- | --- |
| `sample_name` | Required. The sample's name on the site. |
| `oncotree_code` | An [OncoTree](https://oncotree.mskcc.org/) code, such as `LUAD` |
| `cancer_type` | The diagnosis in words, such as `Lung adenocarcinoma` |
| `tissue_of_origin` | The organ of the primary tumour |
| `specimen_kind` | `tumor_tissue`, `normal_tissue`, `biofluid`, `cell_line`, `pdx`, `organoid`, `patient_derived_other`, `engineered_model`, `other` |
| `specimen_site` | Where the specimen was taken: an organ, or `blood`, `bone_marrow`, `lymph_node`, `urine`, `ascites`, `pleural_effusion`, `pericardial_effusion` |
| `disease_state` | `primary`, `metastatic`, `recurrent`, `second_malignancy`, `non_malignant` |
| `cell_line_name` | For a cell line or model: its name, as you use it |
| `rrid` | For a cell line: its Cellosaurus accession, such as `CVCL_0023` |
| `species` | `Homo sapiens`, `Mus musculus`, only when it differs from what the reference genome implies |
| `sex` | `female`, `male` (of the donor, for models too) |
| `age` | Age in years, a number |
| `vital_status`, `days_to_death`, `days_to_last_follow_up` | `Alive` or `Dead`; days |
| `idh_status` | `mutant`, `wildtype` |
| `h3_status` | `k27_altered`, `g34_mutant`, `wildtype` |
| `codel_1p19q` | `codeleted`, `non_codeleted` |
| `assay_strategy` | `wgs`, `wes`, `targeted_panel`, `other`, only when not whole-genome sequencing |
| `assay_analyte` | `genomic_dna`, `cell_free_dna`, only when not genomic DNA from cells |
| `assay_resolution` | `bulk`, `single_cell`, only when not bulk sequencing |
| `assay_read_type` | `short_read`, `long_read`, only to override what the analysis tool implies |

A value in a standard column's own vocabulary is read with high confidence.
Other wording is read when the site recognises it (`F` for female, `GBM`). Otherwise
it is kept as written and has no standardized value. Content never causes an
upload to be refused.

### The upload checks the sheet as soon as you choose it

Before you submit, the page shows how the site will read the sheet. For each
standardized field it shows which columns it read, how many samples got a
value and at what confidence, the values it could not recognise, and the
samples whose columns disagree. It also warns about blank or duplicated
`sample_name` values. Where `sample_name` is duplicated, the last row wins.

The server refuses a sheet only when it has no `sample_name` column, or, on the
edit page, when none of its rows names a sample of the project. Either way,
nothing is changed.

### A sheet on the edit page is a patch

A sheet uploaded when the project is created becomes the samples' metadata. A
sheet uploaded later, on the edit page, changes only what it lists:

* For each sample the sheet names, each column in the sheet replaces that
  column's value.
* **A blank cell clears the value.**
* Columns and samples the sheet leaves out keep what they have.

So to fix a few values, upload a small sheet with `sample_name` plus the
columns you are fixing, for the samples you are fixing. The edit page also
offers **download this project's current sheet**. Edit that file and upload it
back, and only the cells you changed are changed.

### Downloaded `std_` columns are dropped

The project's **Download Metadata** TSV adds the site's standardized values as
`std_` columns (for example `std_cancer_type`, `std_specimen_kind`). If you
upload that file back, those columns are dropped and the upload says so. They
are the site's reading, not your statement. To state a value, put it in the
standard column (`specimen_kind`, not `std_specimen_kind`).

The TSV is an export, not a sheet. It also carries the analysis's own
per-sample values, which would be stored as sheet columns if you uploaded it
back. To edit metadata, start from the current sheet on the edit page instead.

### Deep Renaming with Aliases

If your sheet includes a column named **`sample_name_alias`**, the page offers
a **Remap sample_names with sample_name_alias** option. Ticking it performs a
"Deep Rename": the project is re-processed and its samples are renamed to their
aliases in the database and across the internal files (tables, logs, etc.).
This makes the project easier for others to navigate. On the edit page,
renaming creates a new version of the project, and the box is never ticked for
you.

The original names are kept as `original_sample_name`. A row of a later sheet
matches a sample when its `sample_name`, `original_sample_name` or
`sample_name_alias` holds any of the sample's names.

## Need help?

If you encounter issues during upload or have questions about data formatting, please reach out on our [GitHub issues page](https://github.com/AmpliconSuite/AmpliconRepository/issues). We are happy to help!
