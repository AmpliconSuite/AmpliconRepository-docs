# Analysis Tools

AmpliconRepository.org provides powerful tools for searching, filtering, and analyzing focal amplification data across projects and samples.

## Search

### The home page search box

Choose what to search for, then type:

*   **Genes:** a gene name, such as `MYC`. Use `MYC&EGFR` for both genes on
    the same amplicon, or `MYC|EGFR` for either. Gene names are exact, not `*`
    wildcards. An alias or former name, such as `HER2`, finds the gene under
    every name it has had.
*   **Cancer type:** a cancer type or tissue, such as `glioblastoma`, `lung` or
    `sarcoma`. The list matches names, OncoTree codes and common synonyms.
    When more than one type matches, the first entry, **All N matching types**,
    searches every one of them at once.
*   **Cohort:** a project, found by its name or description, such as `PCAWG`.
*   **Samples:** part of a sample name.

The pills under the box (**Cancer tissue**, **Specimen**, **Tumour sampled**,
**Sequencing**) narrow the search before it runs. **Advanced search** opens
the full search page.

### Advanced search

The **Search** button in the navigation bar opens the full search page. Its
top row takes:

*   **Genes:** add one or more, then choose samples with **any** or **all** of
    them, and, for all, **on the same amplicon** or **anywhere in the sample**.
*   **Projects:** pick one or more projects to search within.
*   **Sample:** part of a sample name. `*` anchors (`NCIH*`), `"quotes"`
    match exactly, `|` is OR and `&` is AND.

**Amplification** chooses the classes to include: ecDNA, FAN, BFB, Complex
non-cyclic, Linear, and No-Amp (samples where no focal amplification was
found).

**Samples** holds the filters on sample metadata. These use the
[standardized metadata](standardized-metadata.md), so one filter finds a type
of sample however each project spelled it. Each pill opens one filter, and
**All filters** opens them all in one panel. Several values in one filter are
an OR, and a sample must match every filter you set.

*   **Cancer type:** type to search, as on the home page, or browse:
    *   **By tissue:** each tissue lists its public sample count. Tick a
        tissue to include every OncoTree cancer type under it, or open its
        **N types** list to pick specific types.
    *   **Cancer type groups:** cancers that OncoTree files under more than
        one tissue, searched as one: Sarcoma, Neuroendocrine, Leukemia,
        Melanoma, Squamous cell carcinoma, Glioma, Rhabdoid tumour, Germ cell
        tumour, Mesothelioma, Glioblastoma (any IDH status, including samples
        labelled GBM before the 2021 WHO reclassification), and Precursor
        lesions (in-situ carcinomas, adenomas, IPMN, MGUS, Barrett esophagus
        and others).
*   **Specimen:** what was sequenced (tumour tissue, normal tissue, body fluid,
    cell line, PDX, organoid, ...), and the **specimen site** where it was
    taken. For a metastasis the site is the metastasis. The primary tumour's
    organ is part of its cancer type.
*   **Tumour sampled:** primary tumour, metastasis, recurrent, second
    malignancy, non-malignant, or not stated. This describes the lesion, not
    the patient. A biopsy of a primary tumour that has spread is still a
    primary tumour sample.
*   **Glioma markers:** IDH, H3 and 1p/19q status. This pill appears once you
    pick a CNS/Brain cancer type or the Glioblastoma group.
*   **Patient:** sex, age range in years (only samples with a recorded age
    match), whether overall survival data exists, and species.
*   **Sequencing:** read type (short reads, analysed by AmpliconArchitect, or
    long reads, analysed by CoRAL), analyte (genomic or cell-free DNA), and
    **reference genome**.
*   **Metadata confidence:** high, medium or low, judged by the sample's least
    certain standardized value. A value a site reviewer decided counts as
    high.

The page address holds the search, so you can bookmark or share it. Above the
results, the page lists the standardized filters the search used. Cancer type
text you typed but did not pick from the list is searched when it names one
type exactly. When it could mean several, the page lists them for you to pick
from.

The API takes the same filters under the same names; see
[Standardized metadata in the API](api.md#standardized-metadata).

### The results

The **Samples** tab lists one row per amplification, so a sample with several
amplifications has several rows. The selection count says how many
amplifications and how many samples you have ticked. The columns are:

*   **Project Name** and **Sample Name**, linking to their pages.
*   **Classification**, in the colour the site's plots use. Hover over it to
    see the feature ID.
*   **Genes:** genes you searched for are highlighted, oncogenes are in bold,
    and past five the rest fold behind a **Show all** button.
*   **Sample Type**, **Cancer Type** and **Tissue:** the standardized specimen,
    OncoTree cancer type (name and code) and tissue. Grey text is the
    project's own wording, shown where there is no standardized value.
*   **Reference:** the reference genome.

The **Projects** tab lists the matching projects. When you are logged in,
**Private Projects** and **Private Samples** tabs list matches in private
projects you are a member of.

## Co-amplification Graph Analysis

The **Co-amplification Graph** tool (available in the navigation bar) allows you to visualize significant gene-gene associations across multiple projects.

### How to use the tool:
1.  **Select Projects:** Select one or more projects from the list. 
    *   **Note:** All selected projects must use the same reference genome group (hg19/GRCh37 OR hg38/GRCh38).
2.  **Generate Graph:** Click "Generate Coamplification Graph."
3.  **Adjust Thresholds:** Use the sliders to filter the graph:
    *   **Significance Threshold:** Filter edges based on the chi-squared significance score (q-value).
    *   **Co-amplification Frequency:** Filter edges based on how often the genes appear together in the same amplicons.
4.  **Visualize:** Interact with the graph to see how genes cluster together.

### Data Export
You can download the graph data as a **CSV file** containing the edges and their associated scores for further offline analysis.

## Batch Downloads

You can download large numbers of samples at once directly from the search results page.

1.  Perform a search to find your samples of interest.
2.  Use the **Select All** or individual checkboxes to select samples.
3.  Click **Download Selected Samples**.

**Large Downloads:**
For batches larger than 100 samples, the system will process your request in the background. Once the zip archive is ready, you will receive an **email with a secure download link** (S3 presigned URL).
