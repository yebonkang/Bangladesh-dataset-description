# Bangladesh-dataset-description
Bangladesh dataset but only description

# Bangladesh dataset
The repository contains:
1. **Sample metadata** in `Metadata/`
2. **Multipanel qPCR results** in `Multipanel results/`
3. **MetaPhlAn profiles**  in `Metaphlan compiled/`
4. ***Vibrio cholerae* genomes & MAGs** in `Vibriocholerae Isolates and MAGs/`
5. ***Klebsiella pneumoniae* MAGs** in `Klebsiellapneumoniae MAGs/`
6. **Weather data** in `weather_data.xlsx`


## Data overview

| Folder OR file | Contents | 
|---|---|
| `Metadata/Bangladesh Metagenomic list.xlsx` | Metadata of samples that have been sequenced so far |
| `Metadata/Sample summary.xlsx` | Counts of collected, qPCR-tested, multipanel-tested and sequenced samples | 
| `Metadata/bangladesh_stools.xlsx` | Metadata of all stool samples (including those that haven't been sequenced) |
| `Multipanel results/Multipanel Result.xlsx` | qPCR results (Take-off Ct, quantity, call) | 
| `Multipanel results/monthly_summary.xlsx` | Positive / negative counts per pathogen per month | 
| `Metaphlan compiled/*.tsv` | MetaPhlAn relative abundances for different sample types | 
| `Vibriocholerae Isolates and MAGs/Isolate genomes/` | 24 assembled *V. cholerae* isolate genomes | 
| `Vibriocholerae Isolates and MAGs/MAGs/` | 11 *V. cholerae* MAGs from human stool & enriched water samples | 
| `Vibriocholerae Isolates and MAGs/Isolate_list_final.xlsx` | Isolate metadata | 
| `Vibriocholerae Isolates and MAGs/MAG_list.xlsx` | MAG metadata |
| `Klebsiellapneumoniae MAGs/MAGs/` | 43 *Klebsiella* MAGs in 3 subfolders by sample type | 
| `Klebsiellapneumoniae MAGs/Klebsiella_bin_info.xlsx` | MAG metadata & Kleborate output |
| `Bangladesh multipanel Vibrio` | Powerpoint slides used during the meeting (for background story) |
| `weather_data.xlsx` | In case you want to do some analyses using weather data |

---

## Sample naming

The same identifiers are used across all files.

| Pattern | Example | Meaning |
|---|---|---|
| `<Group><Household>_<Individual>_<Month>` | `C9_1_May` | Stool from individual 1 in household C9, collected in May |
| `<Site>_<Month>_<Medium>` | `C8_June_APW` | Water sample from site C8 in June, enriched in APW, MacConkey (`Mac`) or both pooled (`mix`) |
| `<sample>.<bin>.fa` | `C9_1_May.25.fa` | MAG: bin 25 from sample `C9_1_May` |
| `*_cow_Elusi`, `*_duck_Elusi` | `I20_cow_Elusi` | Animal stool from the Elusimicrobia sub-study |

- **Group**: `C` (Control) or `I` (Intervention). 
- **Zone**: `A`–`D`, the zone of the household (arbitrary but oh well)
- **Water sites**: `C` = household water at a C household, `S` / `W` = natural water samples
- In the metadata, stool IDs are sometimes written with dots or dashes, for example `C9.1` or `C-9.1`.

---

## 1. Metadata

### `Bangladesh Metagenomic list.xlsx` (sheet `Finalsubmission`)

Metadata for 310 samples that have been sequenced. 

| Column | Description |
|---|---|
| `Sample` | Original sample label |
| `Sample ID` | Individual ID (household.individual) |
| `Group` | `C`, `I`, `Natural water` or `Culture` |
| `Month` | Collection month (Nov 2022–Jun 2023). `Elusi` = Elusimicrobia sub-study in Feb 2025 |
| `Household` | Household ID |
| `Zone` | Zone `A`–`D` |
| `Sample source` | `Stool`, `Stool enrichment`, `Household water`, `Natural water`, `Stool-Elusimicrobia`, `Elusimicrobia culture` |
| `Batch` | Sequencing batch (1–3). We had to separate them into different batches but we tried to randomize the samples to avoid batch effect. |
| `Reads (PE)` | Number of paired-end reads generated from sequencing |

### `Sample summary.xlsx`

Just summary of what have been done to the samples so far

### `Metadata/bangladesh_stools.xlsx`

Similar to `Bangladesh Metagenomic list.xlsx`, but including all stool samples that haven't been sequenced (useful to compare with multipanel data). Similar column structures, but contain additional data on the exact date the sample has been collected. I found it useful to separate the samples weekly rather than monthly when doing correlation analysis (temperature vs. bacterial load)

---

## 2. Multipanel qPCR results

### `Multipanel Result.xlsx`

| Sheet | Contents |
|---|---|
| `Result` | All multipanel results (1,317 stool samples, Nov–Jun) |
| `Filtered` | Removed failed reactions (1,310) |
| `Filtered-Nov` | `Filtered` without November (1,120). **This is the main analysis set.** |
| `Filtered-Ct24` | `Filtered-Nov` with calls marked by Ct cut-off (Ct=24 for now) |
| `Keycolumns` | Lookup of the column groups below |

**Columns info** 
| Column(s) | Description |
|---|---|
| `Multipanel name`, `Multipanel plate`, `Plate no.`, `Well`, `Location` | Plate layout |
| `Sample`, `Sample name`, `Month`, `C/I`, `Household`, `Individual`, `Zone` | Sample metadata |
| `viuB (V. cholerae)`, `eltA (E. coli)`, `ipaH (Shigella)` | Ct values from separate single-target qPCRs done in icddrb. `-` means not detected |
| `Metagenomic?` | `Y` if the sample was also sequenced |
| `Vibrio %` | *Vibrio* relative abundance in the metagenome, where sequenced |
| `Conc_<target>` | Quantity reported by the multipanel for each target well |
| `Ct_<target>` | Ct value (take-off value, not final value) for each target well |
| `Calc_<target>` | Calculated Ct for each target well |
| `Salmonella` … `HAdV (Human adenovirus)` | Call per pathogen: `Present` = detected, blank = not detected |
| `SPIKE` | Internal spike-in control. Should be `Present` in every valid sample |

Some multipanel wells detect several pathogens, for example `Giardia and E.histo` and `SaV b and RV`. The call columns separate them into individual pathogens.

> **Note on sheet `Filtered-Ct24`:** pathogens detected with Ct < 24 are marked `Present`. Pathogens detected with Ct ≥ 24 (up to about 25) hold an **empty text string** `""`. 

> **Note on `Ct_` column values:** Here, we used take-off Ct values, since final Ct values could not be estimated for samples with very low target DNA (they only showed the increase at the last few cycles)

### `monthly_summary.xlsx`

Each row gives `n_total`, `n_tested`, `Positive` and `Negative` for one pathogen in one month.

| Sheet | Contents |
|---|---|
| `ALL` | All months, Nov–Jun |
| `Ct_filtered` | Jan–Jun, with the Ct cut-off applied |
| `Summary` | Totals per pathogen over Jan–Jun (n = 1,120) with `positive_rate` (%) |


### `metagenome_mutlipanel.xlsx`

Comparison of multipanel vs. metagenomic results for those that have been sequenced. 

---

## 3. MetaPhlAn taxonomic profiles (`Metaphlan compiled/`)

These are MetaPhlAn profiles of the metagenomes, compiled into long-format tables. Each row is one taxon at one rank in one sample. 

| File | Samples |
|---|---|
| `metaphlan_HUMANS_compiled.tsv` | 269 human stool metagenomes |
| `metaphlan_WATER_compiled.tsv` | 19 water enrichments (household and natural water) |
| `metaphlan_Culture enrichment_compiled.tsv` | 12 stool enrichments |
| `metaphlan_ELUSIMICROBIA_compiled.tsv` | 10 animal stool / culture samples (Elusimicrobia sub-study in Feb 2025) |

See the [MetaPhlAn documentation](https://github.com/biobakery/metaphlan) for more details.


**Columns info** 
| Column | Description |
|---|---|
| `Sample` | Sample name (matches `Check name` in the metadata) |
| `Sample source` | Sample set. `UNCLASSIFIED` marks the unclassified fraction |
| `Kingdom` … `Species` | Taxonomy with MetaPhlAn prefixes (`k__`, `p__`, … `s__`). `NA` below the rank of the row |
| `Relative_abundance` | Relative abundance (%) at that rank |
| `Estimated_reads` | Estimated read count for the taxon |
| `Total_reads` | Total reads in the sample |

To get species-level abundances, keep the rows where `Species` is not `NA`.

---

## 4. *Vibrio cholerae* isolates and MAGs

### Genome files

- `Isolate genomes/*.fasta`: 24 assemblies from *V. cholerae* isolates
- `MAGs/*.fa`: 11 *V. cholerae* MAGs from water enrichments (10) and stool (1).

### `Isolate_list_final.xlsx`

Info on 24 assemblies from *V. cholerae* isolates

### `MAG_list.xlsx`

Info on 11 *V. cholerae* MAGs assembled from metagenomic data

---

## 5. *Klebsiella pneumoniae* MAGs

### Genome files

`MAGs/<subfolder>/<sample>.<bin>.fa` contains 43 MAGs: 39 *K. pneumoniae* and 4 *K. quasipneumoniae*.

| Subfolder | n | Source |
|---|---|---|
| `direct_stool/` | 28 | Stool metagenomes |
| `enrichment_stool/` | 8 | Stool enriched in culture |
| `enrichment_water/` | 7 | Water enrichments |

### `Klebsiella_bin_info.xlsx`

**Sheet `Klebsiella_bin_info`** Its columns are like those in `MAG_list.xlsx` above, plus:

| Column | Description |
|---|---|
| `Project`, `Type`, `Subject`, `Household` | Project, sample type (`Direct stool` / `Enrichment stool` / `Enrichment water`), individual and household |
| `ST-LV(locus variant)` | MLST sequence type, with locus variants |
| `AMR genes`, `Predicted AMR Phenotype`, `Plasmid` | Antimicrobial resistance and plasmids |

**Sheet `Kleborate`** Output for 42 of the MAGs - MLST (`ST` and the 7 loci), virulence loci (yersiniabactin, colibactin, aerobactin, salmochelin, *rmpADC*), `virulence_score`, acquired resistance genes by drug class, `resistance_score`, and K / O capsule locus typing (`K_locus`, `O_locus` and their confidence). See the [Kleborate documentation](https://github.com/klebgenomics/Kleborate/wiki) for column definitions.


## 6. Weather data

`weather_data.xlsx` weather data (monthly, daily) collected from [public database](https://www.worldweatheronline.com). 


---
