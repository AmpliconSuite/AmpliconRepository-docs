# FAQ

We provide a user guide with [FAQs here](https://github.com/AmpliconSuite/AmpliconSuite-pipeline/blob/master/documentation/GUIDE.md).

## Repository Features

**Why does my project name say "(Processing...)"?**
Large project uploads are processed in the background using the AmpliconSuiteAggregator. This includes validating files, extracting metadata, and building the search index. The project will remain in the "Processing" state until this is complete. You do not need to keep your browser window open.

**I selected many samples for batch download but didn't get a file immediately. What happened?**
For batch downloads exceeding 100 samples, the server prepares the zip archive in the background to ensure stability. Once the archive is ready, you will receive an email (to the address associated with your account) containing a secure link to download the data.

**Does my metadata sheet need a `cancer_type` column?**
No. `sample_name` is the only required column. Adding the standard columns (`oncotree_code` or `cancer_type`, `specimen_kind`, `disease_state`, `sex`, `age` and others) makes your samples findable by the search filters. See [Add Metadata & Rename Samples](getting-started.md#4-add-metadata-rename-samples).

**A sample page shows a cancer type I did not write. Did the site change my metadata?**
No. The site never changes what you uploaded. It also reads your metadata into a controlled vocabulary (OncoTree for cancer types), shown in the sample's **Standardized** metadata with the column and text each value was read from. Your own columns are shown unchanged under **As uploaded**. See [Standardized Metadata](standardized-metadata.md).

**Can I rename my samples after I've already uploaded them?**
Yes. You can perform a "Deep Rename" by uploading a metadata file that includes a `sample_name_alias` column. Go to the "Edit Project" page, upload your metadata, and check the "Remap sample names" option. This will update the sample names across all database records and internal files.

## Technical Questions
**What's the difference between an AA amplicon and an ecDNA, or other focal amplification?**

   - AmpliconArchitect uses the term "amplicon" to represent a bioinformatic concept of a collection of genome intervals linked by structural variants or having close proximity in the linear genome (thus being amplified together). Inside the regions comprising an "amplicon", there may be various focal amplifications. Each focal amplification identified by AmpliconClassifier is termed a "feature". Within an amplicon there may be multiple distinct focal amplifications. E.g., an ecDNA and a BFB or two different ecDNA, etc. AmpliconClassifier would then ID these as `[sampleX]_amplicon1_ecDNA_1` (first ecDNA found in amplicon1 of sampleX).

**What is a "neighboring region" under an ecDNA or BFB?**

   - When AmpliconClassifier finds an ecDNA or a BFB, some amplified segments of the same amplicon may border it but could not be confidently assigned to it. AmpliconClassifier reports them as a neighboring unknown amplification mode region (`unknown_1` in its output). It is not a feature of its own and has no classification: it is listed as *Unassigned*, and it is not counted in any total.
   - On a sample page, an ecDNA or BFB that has one shows **Neighboring region** under its location. Opening it adds a row under the feature with the region's oncogenes, every gene with its copy number, its intervals, its size and its BED file. When two features of an amplicon share the region, it appears under both.
   - A gene search matches genes on the features themselves. Tick **Include neighboring unknown amplification mode regions** to also find the features whose neighboring region holds the gene; the page says how many samples that adds, and the rows found only that way open their region row.
   - A project version uploaded before the site recorded these regions says so on its sample pages ("not recorded"): there, no region means unknown, not none.

**How do I interpret the AA cycles file? Are the entries each an ecDNA?**

   - The contents of the AA cycles file represent bioinformatic decompositions of the AA amplicon. In most cases each entry in that file is a bioinformatic substructure of the true focal amplification structure. Obtaining a completely resolved structure for a focal amplification from short read data is typically not possible unless there is a trivial structure to the focal amplification, there are no SVs missed by the short reads, and heterogeneity is minimal. Consequently, users should think carefully before visualizing these cycles using CycleViz.
