# AmpliconRepository API

AmpliconRepository provides a REST API for finding projects, inspecting project metadata, listing samples, and downloading full project archives from the command line.

Public projects can be listed and downloaded without logging in. Private projects require a personal API token from your AmpliconRepository profile.

Base URL:

```
https://ampliconrepository.org/api/v1
```

!!! tip "You may not need to read this page"

    If you are working with an AI assistant, give it this link and ask your
    question in plain English:

    ```
    https://ampliconrepository.org/llms.txt
    ```

    That file is written for an AI agent rather than a person. It describes
    every endpoint, the traps that produce confidently wrong answers, and the
    conventions this API follows, and it points at the machine-readable
    specification. Assistants that can fetch a URL can go from *"how many
    glioblastoma samples here carry ecDNA?"* to the right query without your
    help.

    Check the answer the way you would check a colleague's: ask which endpoint
    and filters it used, and whether the denominator counts samples or
    amplicons. [Use AmpliconRepository with an AI assistant](ai-assistants.md)
    covers what to ask for.

## Endpoint quick reference

| Method | Endpoint | Auth | Purpose |
| --- | --- | --- | --- |
| `GET` | `/projects/` | optional | List projects (public always; private/hidden with a token) |
| `GET` | `/projects/?name=<substr>` | optional | Same, filtered by case-insensitive name substring |
| `GET` | `/projects/<id>/` | optional | Project metadata |
| `GET` | `/projects/<id>/samples/` | optional | Sample-level metadata for a project |
| `GET` | `/projects/<id>/samples/<name>/` | optional | One sample's rows |
| `GET` | `/projects/<id>/download/` | optional | Download the project `.tar.gz` (302-redirects to storage) |
| `POST` | `/projects/download/` | optional | Resolve several project IDs to download URLs in one call |
| `GET` | `/features/` | optional | Search every amplicon in the repository at once |
| `GET` | `/features/samples/` | optional | The same search, one entry per sample instead of per amplicon |
| `GET` | `/features/facets/` | optional | The values `/features/` can be filtered on, with counts |
| `GET`/`POST`/`DELETE` | `/token/` | browser login | Inspect, regenerate, or revoke your API token. A token cannot authenticate here |
| `GET` | `/openapi.json` | none | Machine-readable specification of every endpoint |
| `GET` | `/` | none | An index of the endpoints above, with absolute URLs |

All responses are JSON except `download/`, which returns a `.tar.gz` archive. Auth is "optional" in the sense that public projects need no token; private projects require one.

If you are searching for amplifications rather than fetching a known project, start at [Search every amplicon](#search-every-amplicon) — one call there replaces a loop over `/projects/` and `/samples/`.

## Setup

Copy these into your shell once; every example below reuses them.

```bash
BASE="https://ampliconrepository.org/api/v1"

# Only needed for private projects — paste a token from your Profile page.
TOKEN="paste-your-token-here"
```

!!! note "No browser User-Agent is needed"

    Every `/api/v1/` path answers a plain `curl`, `requests`, or any other
    client, as of September 2026. Earlier versions of this page told you to set
    a browser `User-Agent`; that is no longer required, and the `-A "$UA"` in
    older scripts is harmless but does nothing. The HTML pages are still gated,
    so a `403` from a page URL is expected and a `403` from an API path means
    something else — see [Common errors](#common-errors).

## Search every amplicon

`GET /features/` searches the amplicons of every project you can see, in one
call. You do not need to find a project first, and this is usually the endpoint
you want.

```bash
# Every ecDNA amplicon containing MYC, across all public projects
curl -s "$BASE/features/?gene_any=MYC&classification=ecDNA"

# MYC and PVT1 on the same amplification, not merely in the same sample
curl -s "$BASE/features/?gene_all=MYC,PVT1&same_amp=true"

# Just the count, with a per-reference-build breakdown
curl -s "$BASE/features/?gene_any=EGFR&count_only=true"
```

The response is `{"count": N, "sample_count": M, "results": [...],
"next_cursor": "...", "reference_builds": {...}, "vocabulary": {...}}`, plus
`gene_terms` when the query names genes. Page by passing the returned
`next_cursor` back as `?cursor=`. Each row carries:

`project_id`, `project_name`, `project_url`, `sample_name`, `sample_url`,
`sample_page_url`, `feature_id`, `classification`, `genes`, `gene_ids`,
`oncogenes`, `locations`, `reference_build`, `feature_max_copy_number`,
`feature_median_copy_number`, `complexity_score`, `captured_interval_length`,
`cancer_type`, `sample_type`, `tissue_of_origin`, `harmonized_values`.

`cancer_type`, `sample_type` and `tissue_of_origin` are the submitter's text.
`harmonized_values` holds the same sample in controlled vocabularies; see
[Standardized metadata](#standardized-metadata).

The four numbers are AmpliconClassifier's per-feature results — the same
values as the "Feature maximum copy number", "Feature median copy number",
"Complexity score" and "Captured interval length" columns of its results
table — so a plot of copy number against class or gene needs no download.
They are `null` on rows that carry no amplicon.

!!! warning "The copy number is the amplification's, not any gene's"

    A feature spans genomic segments at different copy numbers, and a gene on
    one of the lower segments has a lower copy number than the feature's
    maximum. For "the copy number of EGFR in these samples",
    `feature_max_copy_number` is an upper bound. The per-gene value is in the
    project archive, not the API — see
    [What only the archive holds](#what-only-the-archive-holds).

`sample_url` fetches that one sample's rows; `sample_page_url` is the
human-readable page, which is what to cite or hand to a colleague.

Use `?fields=` to ask for a subset — `genes` and `locations` are large, and
omitting them makes a bulk pull much smaller.

!!! warning "`count` counts amplicons; `sample_count` counts samples"

    Most samples carry several rows, and some carry over a hundred, so the two
    numbers are not interchangeable and the gap is big enough to change a
    conclusion. Any "what fraction of samples" question wants `sample_count`
    on both sides of the fraction.

    Do not try to recover it by deduplicating `sample_name` in the results —
    a sample is identified by **project and name together**, and thousands of
    names in this repository occur in more than one project (`COLO320DM` is in
    four). Deduplicating on the name alone silently merges different samples.

!!! warning "Not every row is an amplicon"

    A sample that was analysed and found to carry no focal amplification is a
    result, and it is in the corpus as a row with `classification: "None"` and
    no genes. It is a large minority of the rows.

    So a row count is not an amplicon count. Filter on `classification=None` to
    count the samples that came back clean, and exclude them before reporting
    "how many amplicons" or computing "what fraction of samples carry ecDNA".

### Filters

| Parameter | Notes |
| --- | --- |
| `gene_any`, `gene_all` | Comma-delimited genes. `gene_all` requires all of them. See [Gene names](#gene-names) |
| `same_amp` | With `gene_all`, require the genes on one amplicon rather than one sample |
| `oncogenes_only` | Match against the oncogene list rather than all genes |
| `include_unknown_amp_mode` | `true` to also match genes in a feature's neighboring unknown amplification mode region. See [Gene names](#gene-names) |
| `classification` | `ecDNA`, `BFB`, `Linear`, … — see `/features/facets/` |
| `cancer_type`, `sample_type`, `tissue_of_origin` | Free-text sample metadata, as each submitter wrote it |
| `oncotree`, `grouping`, `specimen_kind`, `disease_state`, `sex`, `age_min`, ... | Standardized sample metadata. See [Standardized metadata](#standardized-metadata) |
| `project_id`, `project_name`, `sample_name` | Restrict to a project or sample. `project_id` may repeat, as an OR. `project_name` is one exact name, with case folded. `sample_name` is exact, with case folded for you |
| `sample_name_contains` | Case-insensitive substring of the sample name — see [Finding a sample by name](#finding-a-sample-by-name) |
| `reference_build` | `hg38`, `hg19`, `mm10`. `GRCh38` and `GRCh37` fold to `hg38` and `hg19` |
| `limit`, `cursor`, `fields`, `count_only` | Paging and response shape |

Gene lists are comma-delimited, because a comma cannot occur in a gene symbol.
**Free-text metadata values are not** — real ones contain commas — so pass several by
repeating the parameter:

```bash
curl -s "$BASE/features/?cancer_type=Breast&cancer_type=Breast%20Adenocarcinoma"
```

Only the free-text metadata filters, the standardized filters that name
values, `classification` and `project_id` repeat. Any other parameter sent
twice with different values is a `400`, not the last value winning.

An unrecognised parameter is a `400` naming the ones that exist, so a `200`
always means your filter was applied.

### Gene names

A gene term can be an NCBI symbol, an alias, a former name or an NCBI Gene ID
(`HER2`, `C17orf37`, `84299`). Each is resolved to one gene, and found under
every name AmpliconSuite used for it in hg19 and hg38 results. The response's
`gene_terms` says what each term was taken to mean, and each row's `gene_ids`
lists the NCBI Gene IDs of its genes.

A name with more than one meaning (`NEU`) is a `400` with code
`ambiguous_gene`, listing the candidates. A name AmpliconSuite does not
annotate is a `400` with code `gene_not_tracked`.

A gene matches on the feature itself. An ecDNA or BFB may also have a
neighboring unknown amplification mode region: segments of its amplicon that
border it but could not be confidently assigned to it (see the
[FAQ](faq.md)). Their genes are listed as each row's
`unknown_amp_mode_genes`, apart from `genes`, and
`include_unknown_amp_mode=true` makes a gene search match them too. Each
row's `matched_in` is `feature`, or `unknown-amp-mode` for a row only that
parameter returns, and every gene search's `unknown_amp_mode` object counts
those rows and their samples, whether they were included or not. A row with
`unknown_amp_mode_known: false` is from a project version for which these
regions were never recorded: an empty list there means unknown, not none.

## One entry per sample

`GET /features/samples/` takes every filter `/features/` takes and answers at
sample granularity instead of amplicon granularity:

```bash
# Which samples carry MYC on ecDNA, rather than which amplicons do
curl -s "$BASE/features/samples/?gene_any=MYC&classification=ecDNA"
```

```json
{
  "count": 412,
  "results": [
    {
      "project_id": "6a5e...",
      "project_name": "CCLE",
      "sample_name": "U2OS_BONE",
      "reference_build": "hg38",
      "row_count": 4,
      "amplicon_count": 4,
      "classifications": ["BFB", "ecDNA"],
      "project_url": "...", "sample_url": "...", "sample_page_url": "..."
    }
  ],
  "next_cursor": null
}
```

`count` is the number of matching samples, and it always equals `sample_count`
from the same query against `/features/`. `amplicon_count` of `0` means the
sample was analysed and nothing focal was found — a result, not a gap.

## Finding a sample by name

`sample_name=` is an **exact** match, with case folded for you. There is no
need to lowercase, strip punctuation, or fetch a whole project to search it
client-side.

For a name you only half know — the same cell line may be recorded here as
`U2OS_BONE`, or with a clone suffix like `G-292_clone_A141B1` —
`sample_name_contains=` is a plain case-insensitive substring. It is literal
text: no wildcards, no operators.

```bash
curl -s "$BASE/features/samples/?sample_name_contains=U2OS"
```

!!! danger "A name that contains another name is a different sample"

    `HOS` and `HOS-MNNG` are different cell lines, and hundreds of sample
    names in this repository are a prefix of another one (`COLO320` is a
    prefix of five). Substring and prefix matching will happily merge them.

    So resolve names through `/features/samples/`, look at the candidates it
    returns, and decide which one you meant — then query that exact
    `sample_name`. Summing the matches is almost never right.

## What you can filter on

`GET /features/facets/` returns every value present in the metadata fields,
with a count for each, plus `total_rows`:

```bash
curl -s "$BASE/features/facets/" | jq '.facets.classification'
curl -s "$BASE/features/facets/" | jq '.total_rows'
```

The shape, with counts standing in for whatever the repository holds when you
call it:

```json
{
  "total_rows": 37795,
  "facets": {
    "classification":    [{"value": "ecDNA", "count": 4193}, ...],
    "cancer_type":       [...],
    "sample_type":       [...],
    "tissue_of_origin":  [...],
    "reference_build":   [...],
    "oncotree":          [{"value": "BRAIN", "count": 5613, "label": "CNS/Brain"}, ...],
    "grouping":          [{"value": "GBM", "count": 609}, ...],
    "specimen_kind":     [...],
    "disease_state":     [...],
    ...
  },
  "vocabulary": {"oncotree": "oncotree_2026_11_20", "vocab_version": "..."}
}
```

Every value listed here is filterable under the name it is listed under, and
returns exactly the count shown. The standardized facets are described under
[Standardized metadata](#standardized-metadata).

!!! warning "`total_rows` is there for a reason: a filtered count is a floor"

    `cancer_type`, `sample_type`, and `tissue_of_origin` are free text supplied
    by whoever submitted each project. They are not controlled vocabularies,
    they are not unified across projects, and **many samples carry no value at
    all**.

    A sample whose submitter never recorded a cancer type appears in no
    `cancer_type` facet entry and can never be reached by a filter on it. So
    compare the facet counts for a field against `total_rows`: the shortfall is
    what no filter on that field can see. Report it alongside any number you
    derive.

    Per project, the project object answers the same question directly:
    `metadata_coverage` gives the fraction of that project's rows carrying
    each of the three fields. A `0.0` means the project recorded none of it,
    so a filter on that field returns an empty result that is not an answer.

    Two more consequences. Case is folded for you, so `lung` and `Lung` are one
    facet entry with one count — but granularity is not: `Breast` and `Breast
    Adenocarcinoma` are separate values over overlapping samples, so query the
    spellings the facets endpoint actually lists. And `NA` is a recorded value
    meaning "not applicable", not a gap.

    To ask for every sample of a kind rather than every spelling of it, use
    the standardized filters below. They have the same limit: a sample whose
    project states nothing for a field is in no facet entry for it.

## Standardized metadata

The site also reads each sample's metadata into controlled vocabularies:
OncoTree for cancer type, closed lists for the other fields. What these values
mean, and where they come from, is on the
[Standardized Metadata](standardized-metadata.md) page. In the API they are
separate parameters, and the free-text ones above keep their meaning.

```bash
# Every lung cancer, however each project spelled it
curl -s "$BASE/features/samples/?oncotree=LUNG"

# Every sarcoma, across the tissues OncoTree files them under
curl -s "$BASE/features/?grouping=SARCOMA&classification=ecDNA"

# IDH-mutant diffuse gliomas
curl -s "$BASE/features/samples/?oncotree=DIFG&idh_status=mutant"

# Metastases sampled from the liver
curl -s "$BASE/features/samples/?disease_state=metastatic&specimen_site=LIVER"
```

| Parameter | Values |
| --- | --- |
| `oncotree` | An OncoTree code, matching that node and everything under it. `?oncotree=LUNG` returns lung adenocarcinomas, squamous cell carcinomas, small cell carcinomas, and samples coded only as lung. Case-insensitive |
| `grouping` | A named set of codes searched as one, for cancers OncoTree files under several tissues: `GBM` (glioblastoma of any IDH status, including samples labelled before the 2021 WHO reclassification), `GLIOMA`, `SARCOMA`, `LEUKEMIA`, `MELANOMA`, `SQUAMOUS`, `NEUROENDOCRINE`, `RHABDOID`, `GERM_CELL`, `MESOTHELIOMA`, `PRECURSOR` (precancerous lesions) |
| `specimen_kind` | `tumor_tissue`, `normal_tissue`, `biofluid`, `cell_line`, `pdx`, `organoid`, `patient_derived_other`, `engineered_model`, `other` |
| `specimen_site` | Where the sample was taken: an OncoTree tissue (`LIVER`), or `blood`, `bone_marrow`, `lymph_node`, `urine`, `ascites`, `pleural_effusion`, `pericardial_effusion`. For a metastasis, the metastasis |
| `disease_state` | `primary`, `metastatic`, `recurrent`, `second_malignancy`, `non_malignant` |
| `sex` | `female`, `male` |
| `species` | An NCBI Taxonomy id or name: `9606` (`Homo sapiens`), `10090` (`Mus musculus`) |
| `assay_strategy`, `assay_analyte`, `assay_resolution`, `assay_read_type` | `wgs`, `wes`, `targeted_panel`, `other`; `genomic_dna`, `cell_free_dna`; `bulk`, `single_cell`; `short_read`, `long_read` |
| `idh_status`, `h3_status`, `codel_1p19q` | `mutant`, `wildtype`; `k27_altered`, `g34_mutant`, `wildtype`; `codeleted`, `non_codeleted`. As the metadata states them, or as the cancer type names them (`GB` is IDH-wildtype) |
| `pediatric`, `has_os` | `true` or `false`: under 18; has overall survival data |
| `age_min`, `age_max` | Years, inclusive. Only samples with an age in years match |
| `min_confidence` | `low`, `medium`, `high`, `human`: keep samples none of whose standardized values is below it |
| `confidence` | `high`, `medium`, `low`: keep samples whose least certain value is at that level. A value a person decided counts as high |

`sex`, `disease_state` and `specimen_site` also take `not_stated`, for samples
with no value. Several values of one parameter are an OR, repeated or
comma-joined (`?grouping=SARCOMA,MELANOMA`). A value outside the vocabulary is
a `400` naming the valid ones, never an empty result. `/features/facets/`
lists the values that occur, with counts, and with a `label` for OncoTree
codes, taxon ids and specimen sites.

### In responses

Each row from `/features/` carries **`harmonized_values`**: the sample's values
as the filters match them, with `confidence`, the level of its least certain
value (`human` when a person decided every one).

```json
"harmonized_values": {
  "cancer_type": "GB", "cancer_type_name": "Glioblastoma, IDH-Wildtype",
  "tissue": "BRAIN", "tissue_name": "CNS/Brain", "groupings": ["GBM"],
  "specimen_kind": "cell_line", "specimen_site": null, "disease_state": null,
  "species": 9606, "sex": null, "age_years": null, "pediatric": null,
  "has_os": false, "assay_strategy": "wgs", "assay_analyte": "genomic_dna",
  "assay_resolution": "bulk", "assay_read_type": "short_read",
  "idh_status": "wildtype", "h3_status": null, "codel_1p19q": null,
  "confidence": "high"
}
```

Each sample from `/features/samples/`, and each row from the one-sample
endpoint `/projects/<id>/samples/<name>/`, carries **`harmonized`**: per field,
a record with

- `value`, or, when there is none, `absence_reason`: `missing`, `unmappable`,
  `not_applicable` or `conflicting`. A non-malignant sample that names no
  cancer has cancer type `not_applicable`, not `missing`;
- `source`: `human`, `id_lookup`, `column`, `synonym`, or `site_default` for a
  sequencing part no column states;
- `confidence`: `high`, `medium` or `low`;
- `evidence`: the columns and raw values it was read from;
- `rule` and `vocab_version`.

```json
"cancer_type": {
  "value": {"code": "GB", "name": "Glioblastoma, IDH-Wildtype", "tissue": "CNS/Brain", ...},
  "absence_reason": null,
  "source": "id_lookup",
  "confidence": "high",
  "evidence": [{"column": "sample_identity", "raw_value": "GBM39HSR_Wu2019"}],
  ...
}
```

A value is only as good as its source, so say which one you relied on when
you report a number. Search responses carry `vocabulary`, the OncoTree
release in use, to cite.

Standardized values cover public projects and, for their members with a
token, private ones.

## Machine-readable specification

```bash
curl -s "$BASE/openapi.json"
```

The complete OpenAPI 3 description of every endpoint, parameter, and response
field. If you are generating a client, or pointing an AI assistant at this API,
fetch this rather than scraping the page you are reading — see
[Use AmpliconRepository with an AI assistant](ai-assistants.md).

## List public projects

Anyone can list public AmpliconRepository projects. No login or token is required.

```bash
curl -s "$BASE/projects/"
```

The response is a JSON array. Each project includes `project_name`, `id`, `sample_count`, `visibility`, `description`, `reference_genome`, `metadata_coverage`, and more. Use the `id` value when downloading a project.

`description` is worth reading before you query: it is written by whoever
submitted the project and states the cohort, the paper and the selection
criteria — context that appears nowhere in the feature rows.

If `jq` is installed, print a simple project-name list:

```bash
curl -s "$BASE/projects/" \
  | jq -r '.[].project_name'
```

Print project names with their download IDs and sample counts:

```bash
curl -s "$BASE/projects/" \
  | jq -r '.[] | [.project_name, .id, .sample_count] | @tsv'
```

Filter public projects by a case-insensitive project-name substring:

```bash
curl -s "$BASE/projects/?name=CCLE" \
  | jq -r '.[] | [.project_name, .id, .sample_count, .visibility] | @tsv'
```

## Download one project

Each project has a stable project ID. Use that ID in the download endpoint:

```bash
PROJECT_ID="64a1b2c3d4e5f6a7b8c9d0e1"

curl -sS -L -o "${PROJECT_ID}.tar.gz" "$BASE/projects/${PROJECT_ID}/download/"
```

- `-L` is **required**: production downloads 302-redirect to a short-lived storage URL.
- `-o <filename>` names the output file. Do **not** use `curl -O` here — the endpoint URL ends in `/download/` and carries no filename for curl to derive, so `-O` fails with `curl: (23) Failed writing received data to disk`.

The downloaded file is a `.tar.gz` archive containing the project output packaged by AmpliconSuiteAggregator. Inside, `results/aggregated_results.csv` holds the combined per-feature table; see [Project Archive Structure](project-structure.md) for the rest.

Archives are large, and for the big projects they are several gigabytes. If you are answering a question about genes, classifications or metadata, `/features/` already answers it without the download.

### What only the archive holds

The API reports each feature's summary. The archive is the complete
AmpliconSuite output the submitter uploaded, and it holds what the API does
not. Decide from this list whether a question needs the download:

- **Per-gene copy number and truncation** — `*_gene_list.tsv`, columns
  `gene_cn` and `truncated`. A search row's `feature_id` is that file's
  `sample_name`, `amplicon_number` and `feature` columns joined with
  underscores, so the two join directly.
- **The reconstruction itself** — `*_cycles.txt` (the segments, their copy
  numbers, and the paths and cycles AmpliconArchitect assembled from them)
  and `*_graph.txt` (the breakpoint graph), one pair per amplicon.
- **Feature intervals as BED** — `*_classification_bed_files/`, one file per
  feature. Absent from some older archives.
- **Per-amplicon classification detail** —
  `*_amplicon_classification_profiles.tsv` and `*_SV_summaries/`.
- **Genome-wide copy number** — each sample's `*_CNV_CALLS.bed`, when the
  submitter included it.
- **Figures** — AmpliconArchitect's amplicon plots as PNG and PDF.

The
[AmpliconClassifier README](https://github.com/AmpliconSuite/AmpliconClassifier/blob/main/README.md#3-outputs)
defines every file and column. Find files with a glob under `results/`:
archives built by the current aggregator put one gene list at
`results/consolidated_classification/` and each sample's cycles under
`results/samples/<sample>/`; projects submitted before the layout was
standardised keep them wherever the submitter's run wrote them, sometimes one
gene list per sample. Skip names starting with `._`, macOS resource forks some
uploads carry.

```bash
tar -xzf "${PROJECT_ID}.tar.gz"
find results -name '*_gene_list.tsv' | xargs awk -F'\t' '$4 == "EGFR" {print FILENAME, $1, $2, $3, $5}'
```

## Private projects

Private projects require an API token.

To create a token:

1. Log in at [ampliconrepository.org](https://ampliconrepository.org).
2. Open your Profile page.
3. Under **Developer API Token**, choose **Generate / Regenerate Token**.
4. Copy the token when it is shown (it is displayed only once).

Set `TOKEN` (see [Setup](#setup)) and add the `Authorization` header:

```bash
PROJECT_ID="64a1b2c3d4e5f6a7b8c9d0e1"

curl -sS -L -H "Authorization: Token ${TOKEN}" \
  -o "${PROJECT_ID}.tar.gz" "$BASE/projects/${PROJECT_ID}/download/"
```

The same token also lets you list private projects where you are a project member (they appear alongside public ones):

```bash
curl -s -H "Authorization: Token ${TOKEN}" "$BASE/projects/" \
  | jq -r '.[] | [.project_name, .id, .visibility] | @tsv'
```

## Download several projects

The batch endpoint resolves a list of project IDs to individual download URLs in one call. IDs that are missing, inaccessible, or have no archive are returned in `skipped`.

```bash
curl -s -X POST "$BASE/projects/download/" \
  -H "Content-Type: application/json" \
  -d '{"ids": ["id1", "id2", "id3"]}'
```

For public projects, omit the `-H "Authorization: Token ..."` header. With `jq`, download every resolved archive:

```bash
curl -s -H "Authorization: Token ${TOKEN}" -X POST "$BASE/projects/download/" \
  -H "Content-Type: application/json" \
  -d '{"ids": ["id1", "id2", "id3"]}' \
  | jq -r '.downloads[] | [.id, .download_url] | @tsv' \
  | while IFS=$'\t' read -r id url; do
      curl -sS -L -H "Authorization: Token ${TOKEN}" -o "${id}.tar.gz" "$url"
    done
```

## Inspect project metadata and samples

Project metadata:

```bash
curl -s "$BASE/projects/${PROJECT_ID}/"
```

The project's sample rows: one JSON object per row of AmpliconClassifier's
results table, so a sample with several features has several. Column names
are the results table's, with spaces replaced by underscores:

```bash
curl -s "$BASE/projects/${PROJECT_ID}/samples/"
```

One sample's rows, each carrying the sample's standardized metadata as
`harmonized`:

```bash
curl -s "$BASE/projects/${PROJECT_ID}/samples/GBM39/"
```

Add the token header for private projects:

```bash
curl -s -H "Authorization: Token ${TOKEN}" "$BASE/projects/${PROJECT_ID}/samples/"
```

## Common errors

| Status | Meaning |
| --- | --- |
| `400` | Bad request, such as a batch request where `ids` is not a JSON array. |
| `401` | A token is missing, invalid, or not authorized for the private project. |
| `403` | You are authenticated but not a member of the private project. Retrying with the same token will not succeed. |
| `404` | The project or downloadable archive was not found. |
| `429` | Rate limited. The response carries a `Retry-After` header and a `retry_after` field, both in seconds. Wait that long. |
| `503` | Temporarily unavailable — either the archive from storage, or (`code: index_unavailable`) the amplicon search index while it rebuilds. Retry shortly; an empty result would be wrong. |

Errors carry a uniform body:

```json
{"error": "human-readable explanation", "code": "machine_readable_code"}
```

Branch on `code`, not on the prose in `error`. The prose may be reworded; the
code will not.

`400` includes cases worth knowing: an unrecognised query parameter is
**rejected**, not ignored, and the error names the parameters that do exist. A
`200` therefore means your filter was applied. So is a standardized value
outside its vocabulary, a parameter that takes one value sent twice with
different values (`invalid_parameter`), and a gene name with no single
meaning (`ambiguous_gene`).

</content>
</invoke>
