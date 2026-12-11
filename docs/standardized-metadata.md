# Standardized Metadata

Every project comes with sample metadata written by whoever submitted it. One
project says `GBM`, another `Glioblastoma multiforme`, a third gives only an
OncoTree code. To let you search across projects, AmpliconRepository also
reads each sample's metadata into a fixed vocabulary. These are its
**standardized values**.

## What it is

- **Cancer type** is an [OncoTree](https://oncotree.mskcc.org/) code, from one
  pinned release of OncoTree. The release in use is named on the upload page
  and in every API search response (`vocabulary`); at the time of writing it
  is `oncotree_2026_11_20`. A value is the most specific OncoTree node the
  metadata supports, and no more specific: a sample recorded only as "lung"
  is coded `LUNG`, not guessed down to a subtype.
- **Every other field** has a closed list of values (for example, `primary`,
  `metastatic`, `recurrent`, `second_malignancy` or `non_malignant` for the
  tumour sampled).
- **The submitter's text is never changed.** The standardized values are
  stored beside it. The sample page, the downloads and the API show both.

Standardized values exist for public projects. Members of a private project
see them for that project too.

## The fields

| Field | What it means | Values |
| --- | --- | --- |
| Cancer type | The diagnosis | an OncoTree code, such as `LUAD` |
| Tissue | The organ of the primary tumour; for a metastasis, still the primary's organ | an OncoTree tissue, such as `LUNG` or `BRAIN` |
| Specimen | What was sequenced | `tumor_tissue`, `normal_tissue`, `biofluid`, `cell_line`, `pdx`, `organoid`, `patient_derived_other`, `engineered_model`, `other` |
| Specimen site | Where in the body the specimen was taken; for a metastasis, the site of the metastasis | an OncoTree tissue, or `blood`, `bone_marrow`, `lymph_node`, `urine`, `ascites`, `pleural_effusion`, `pericardial_effusion` |
| Tumour sampled | Which lesion the sample came from: the primary tumour, a metastasis, a recurrence. It describes the lesion, not the patient | `primary`, `metastatic`, `recurrent`, `second_malignancy`, `non_malignant` |
| Model | For a cell line or other model: its name, with Cellosaurus and DepMap identifiers where known | |
| Species | | `Homo sapiens`, `Mus musculus` |
| Sex | Of the donor, for models too | `female`, `male` |
| Age | In years | a number; "under 18" follows from it |
| Overall survival | Days, and whether the patient died or was alive at last follow-up | |
| Sequencing | Strategy, analyte, resolution and read type | `wgs`, `wes`, `targeted_panel`, `other`; `genomic_dna`, `cell_free_dna`; `bulk`, `single_cell`; `short_read`, `long_read` |
| Glioma markers | IDH status, H3 status and 1p/19q codeletion | `mutant`, `wildtype`; `k27_altered`, `g34_mutant`, `wildtype`; `codeleted`, `non_codeleted` |

A few values are facts about the site rather than readings of a sheet. Every
sample is taken to be bulk whole-genome sequencing of genomic DNA unless its
metadata says otherwise. The read type follows from the tool that analysed the
sample: short reads for AmpliconArchitect, long reads for CoRAL. The species
follows from the reference genome unless the metadata says otherwise.

The glioma markers come from the metadata, or from a cancer type whose name
states them: Glioblastoma, IDH-wildtype (`GB`) is IDH-wildtype. Outside the
gliomas they apply only when the metadata states them.

## When there is no value

A field with no value carries the reason:

| Shown as | API value | Meaning |
| --- | --- | --- |
| Not stated | `missing` | Nothing in the metadata speaks to this field. |
| Not recognised | `unmappable` | The metadata says something, but it names no value in the vocabulary. |
| The metadata disagrees | `conflicting` | Two columns give different values. |
| Does not apply | `not_applicable` | The field makes no sense for this sample: survival for a cell line, or the cancer type of a non-malignant sample that names no cancer. |

A non-malignant sample that does name a cancer, such as a matched normal
recorded with its patient's tumour type, keeps that cancer type.

## Where each value came from

Each value records its **source** and the **evidence**, meaning the column and
the text it was read from.

| Source | Meaning | Confidence |
| --- | --- | --- |
| `id_lookup` | From an identifier: an OncoTree code, a Cellosaurus accession, the reference genome, the analysis tool, or the sample's name, when it is on the site's reviewed list of named samples | high |
| `column` | Read as written from a column that holds the quantity, such as age in years or survival in days | high |
| `synonym` | The text matched an OncoTree name exactly (high), or a reviewed synonym (medium) | high or medium |
| `site_default` | A sequencing part no column states (see above) | high |
| `human` | A site reviewer decided it, from the metadata shown, the publication, or lab records | as the reviewer states it, or none |

Tissue and the glioma markers can also follow from the cancer type, and the
sample page then says "Follows from the cancer type".

Confidence is one of three labels, `high`, `medium` and `low`. Treat a low
value as a guess. A sample's overall confidence is that of its least certain
value.

## Where you see it

- **Sample page.** **View Metadata** opens a **Standardized** section, one row
  per field with its value, its confidence when not high, and where it came
  from, above an **As uploaded** section with the submitter's columns
  unchanged. Fields nothing states are listed together as "Not stated".
- **Project page.** **Metadata Summary** shows the share of samples with a
  standardized value for each main field, and a breakdown of cancer types. A
  **Standardized / As uploaded** switch toggles the breakdown between OncoTree
  types and the text the submitter wrote. Click a type to search its samples in
  this project.
- **Search.** The cancer type, specimen and other sample filters, and the
  Sample Type, Cancer Type and Tissue columns of the results, use the
  standardized values. See [Analysis Tools](analysis-tools.md).
- **Downloads.** The project's **Download Metadata** TSV has every uploaded
  column first, then the standardized values as `std_` columns:
  `std_cancer_type`, `std_cancer_type_name`, `std_tissue`,
  `std_specimen_kind`, `std_age_years` and so on. Each field also has a
  `std_<field>_source` column. It holds the source and confidence
  (`synonym/medium`, `id_lookup/high`, `human`), or the reason for no value
  (`missing`, `unmappable`, `conflicting`, `not_applicable`). If a sheet
  already uses one of those column names, the prefix becomes `amprepo_std_`.
  A sample's **Download Metadata** JSON carries the same keys.
- **API.** Search filters such as `?oncotree=LUNG` and `?grouping=SARCOMA`,
  plus the `harmonized_values` and `harmonized` response fields. See
  [Standardized metadata in the API](api.md#standardized-metadata).

## If a value is wrong

The values are read from the metadata sheet, so the usual fix is to correct
the sheet. Put the value in its standard column (for example, a
`disease_state` column reading `metastatic`), then upload the sheet on the
project's edit page. See
[Add Metadata & Rename Samples](getting-started.md#4-add-metadata-rename-samples).
To report a value the sheet cannot fix, use the
[GitHub issues page](https://github.com/AmpliconSuite/AmpliconRepository/issues).
