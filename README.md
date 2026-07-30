# IUCN Critically Endangered Species Database

IUCN Red List critically endangered species database. 9,586 species across plants, animals, fungi, and chromista with full taxonomy.

## What is this?

This repository provides a **ready-to-use database** of iucn critically endangered species database with **9,586 records**. Available as SQLite database and SQL dumps — ideal for developers, data analysts, and fintech applications.

## Downloads

| Format | Description | Link |
|---|---|---|
| **SQLite** | Single database file, ready to query | [Releases](../../releases) |
| **SQL** | SQL dump, import into MySQL/PostgreSQL/etc. | [Releases](../../releases) |
| **Excel / CSV / PDF** | Formatted spreadsheets | [listbase.org](https://listbase.org/en/science/) |

## Database Schema

```sql
CREATE TABLE species (
  taxonid TEXT,
  scientific_name TEXT NOT NULL,
  main_common_name TEXT,
  kingdom_name TEXT,
  phylum_name TEXT,
  class_name TEXT,
  order_name TEXT,
  family_name TEXT,
  genus_name TEXT,
  category TEXT,
  taxonomic_authority TEXT
);
CREATE INDEX idx_species_scientific_name ON species (scientific_name);
CREATE INDEX idx_species_kingdom_name ON species (kingdom_name);
CREATE INDEX idx_species_class_name ON species (class_name);
```

## Stats

- **9,586** records
- **1** datasets
- Updated: **2026-07-30**

## Preview

| taxonid | scientific_name | main_common_name | kingdom_name | phylum_name | class_name | order_name | family_name | genus_name | category | taxonomic_authority |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 31666 | Psidium claraense |  | PLANTAE | TRACHEOPHYTA | MAGNOLIOPSIDA | MYRTALES | MYRTACEAE | Psidium | CR | Urb. |
| 31669 | Henriettea punctata |  | PLANTAE | TRACHEOPHYTA | MAGNOLIOPSIDA | MYRTALES | MELASTOMATACEAE | Henriettea | CR | (Griseb.) M.Gómez |
| 31682 | Aralia rex |  | PLANTAE | TRACHEOPHYTA | MAGNOLIOPSIDA | APIALES | ARALIACEAE | Aralia | CR | (Ekman) J.Wen |
| 31684 | Ximenia roigii | Almendro de costa | PLANTAE | TRACHEOPHYTA | MAGNOLIOPSIDA | SANTALALES | XIMENIACEAE | Ximenia | CR | León |
| 31690 | Synapsis ilicifolia | Chicharrón | PLANTAE | TRACHEOPHYTA | MAGNOLIOPSIDA | LAMIALES | SCHLEGELIACEAE | Synapsis | CR | Griseb. |
| 31712 | Mezzettia herveyana |  | PLANTAE | TRACHEOPHYTA | MAGNOLIOPSIDA | MAGNOLIALES | ANNONACEAE | Mezzettia | CR | Oliver |
| 31715 | Monoon glabrum |  | PLANTAE | TRACHEOPHYTA | MAGNOLIOPSIDA | MAGNOLIALES | ANNONACEAE | Monoon | CR | (Hook.f. &amp;amp; Thomson) B.Xue &amp;amp; R.M. |
| 31716 | Polyalthia hirtifolia |  | PLANTAE | TRACHEOPHYTA | MAGNOLIOPSIDA | MAGNOLIALES | ANNONACEAE | Polyalthia | CR | J.Sinclair |
| 31724 | Pseuduvaria taipingensis |  | PLANTAE | TRACHEOPHYTA | MAGNOLIOPSIDA | MAGNOLIALES | ANNONACEAE | Pseuduvaria | CR | J. Sincl. |
| 31756 | Melanochyla fasciculiflora |  | PLANTAE | TRACHEOPHYTA | MAGNOLIOPSIDA | SAPINDALES | ANACARDIACEAE | Melanochyla | CR | Kochummen |
| 31765 | Parashorea globosa | White Seraya | PLANTAE | TRACHEOPHYTA | MAGNOLIOPSIDA | MALVALES | DIPTEROCARPACEAE | Parashorea | CR | Symington |
| 31810 | Aquilaria rostrata |  | PLANTAE | TRACHEOPHYTA | MAGNOLIOPSIDA | MALVALES | THYMELAEACEAE | Aquilaria | CR | Ridl. |
| 31866 | Alangium circulare |  | PLANTAE | TRACHEOPHYTA | MAGNOLIOPSIDA | CORNALES | CORNACEAE | Alangium | CR | Stone &amp;amp; Kochummen |
| 31895 | Dipterocarpus cuspidatus |  | PLANTAE | TRACHEOPHYTA | MAGNOLIOPSIDA | MALVALES | DIPTEROCARPACEAE | Dipterocarpus | CR | Ashton |
| 31898 | Hopea andersonii subsp. basalticola |  | PLANTAE | TRACHEOPHYTA | MAGNOLIOPSIDA | MALVALES | DIPTEROCARPACEAE | Hopea | CR | P.S.Ashton |
| ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... |

*Showing 15 of 9,586 records*

## Release Files

| File | Records | Description |
|---|---|---|
| `endangered-species.db` | 9,586 | SQLite database (all data) |
| `endangered-species.sql` | 1-9,586 | SQL dump |


## Usage

### SQLite
```bash
sqlite3 endangered-species.db "SELECT scientific_name, main_common_name, class_name FROM species WHERE kingdom_name = 'ANIMALIA' AND class_name = 'MAMMALIA' ORDER BY scientific_name;"
```

### Import SQL (MySQL)
```bash
mysql -u root -p your_database < endangered-species.sql
```

### Import SQL (PostgreSQL)
```bash
psql -U postgres -d your_database -f endangered-species.sql
```

## Use Cases

- **Conservation research** — Analyze critically endangered species by taxonomy and region
- **Biodiversity monitoring** — Track species at risk across kingdoms and classes
- **Education** — Teach students about endangered species with real data
- **Environmental impact** — Assess which taxonomic groups are most threatened
- **Data journalism** — Visualize extinction risk across the tree of life

## FAQ

### What does &#39;critically endangered&#39; mean?
Critically Endangered (CR) is the highest risk category on the IUCN Red List before Extinct in the Wild. Species in this category face an extremely high risk of extinction in the wild.

### What taxonomic data is included?
Each species includes full taxonomy: kingdom, phylum, class, order, family, genus, scientific name, common name, and taxonomic authority.

### How many species are in each kingdom?
PLANTAE (6,204), ANIMALIA (3,332), FUNGI (46), CHROMISTA (4). Plants make up the majority of critically endangered species.

### How often is this data updated?
The database is updated monthly. Check the [Releases](../../releases) page for the latest version.

### How do I find all critically endangered mammals?
```sql
SELECT scientific_name, main_common_name FROM species WHERE class_name = 'MAMMALIA' ORDER BY scientific_name;
```

### How do I count species by class?
```sql
SELECT class_name, COUNT(*) as count FROM species GROUP BY class_name ORDER BY count DESC;
```


## Browse by Kingdom (4)

| Kingdom | Records | Details |
|---|---|---|
| PLANTAE | 6,204 | [View](kingdoms/PLANTAE/) |
| ANIMALIA | 3,332 | [View](kingdoms/ANIMALIA/) |
| FUNGI | 46 | [View](kingdoms/FUNGI/) |
| CHROMISTA | 4 | [View](kingdoms/CHROMISTA/) |

## Browse by Class (43)

| Class | Records | Details |
|---|---|---|
| MAGNOLIOPSIDA | 5,034 | [View](classes/MAGNOLIOPSIDA/) |
| LILIOPSIDA | 931 | [View](classes/LILIOPSIDA/) |
| AMPHIBIA | 756 | [View](classes/AMPHIBIA/) |
| ACTINOPTERYGII | 607 | [View](classes/ACTINOPTERYGII/) |
| GASTROPODA | 441 | [View](classes/GASTROPODA/) |
| INSECTA | 388 | [View](classes/INSECTA/) |
| REPTILIA | 357 | [View](classes/REPTILIA/) |
| AVES | 223 | [View](classes/AVES/) |
| MAMMALIA | 158 | [View](classes/MAMMALIA/) |
| CHONDRICHTHYES | 96 | [View](classes/CHONDRICHTHYES/) |
| MALACOSTRACA | 93 | [View](classes/MALACOSTRACA/) |
| ARACHNIDA | 79 | [View](classes/ARACHNIDA/) |
| POLYPODIOPSIDA | 74 | [View](classes/POLYPODIOPSIDA/) |
| CYCADOPSIDA | 65 | [View](classes/CYCADOPSIDA/) |
| BIVALVIA | 40 | [View](classes/BIVALVIA/) |
| DIPLOPODA | 37 | [View](classes/DIPLOPODA/) |
| ANTHOZOA | 31 | [View](classes/ANTHOZOA/) |
| PINOPSIDA | 30 | [View](classes/PINOPSIDA/) |
| BRYOPSIDA | 26 | [View](classes/BRYOPSIDA/) |
| LECANOROMYCETES | 17 | [View](classes/LECANOROMYCETES/) |
| AGARICOMYCETES | 17 | [View](classes/AGARICOMYCETES/) |
| LYCOPODIOPSIDA | 16 | [View](classes/LYCOPODIOPSIDA/) |
| JUNGERMANNIOPSIDA | 14 | [View](classes/JUNGERMANNIOPSIDA/) |
| CLITELLATA | 7 | [View](classes/CLITELLATA/) |
| FLORIDEOPHYCEAE | 6 | [View](classes/FLORIDEOPHYCEAE/) |
| SPHAGNOPSIDA | 6 | [View](classes/SPHAGNOPSIDA/) |
| ARTHONIOMYCETES | 5 | [View](classes/ARTHONIOMYCETES/) |
| PHAEOPHYCEAE | 4 | [View](classes/PHAEOPHYCEAE/) |
| HYDROZOA | 4 | [View](classes/HYDROZOA/) |
| PETROMYZONTI | 4 | [View](classes/PETROMYZONTI/) |
| CHILOPODA | 3 | [View](classes/CHILOPODA/) |
| COLLEMBOLA | 3 | [View](classes/COLLEMBOLA/) |
| MARCHANTIOPSIDA | 2 | [View](classes/MARCHANTIOPSIDA/) |
| SORDARIOMYCETES | 2 | [View](classes/SORDARIOMYCETES/) |
| BRANCHIOPODA | 2 | [View](classes/BRANCHIOPODA/) |
| CEPHALOPODA | 1 | [View](classes/CEPHALOPODA/) |
| MYXINI | 1 | [View](classes/MYXINI/) |
| EXOBASIDIOMYCETES | 1 | [View](classes/EXOBASIDIOMYCETES/) |
| USTILAGINOMYCETES | 1 | [View](classes/USTILAGINOMYCETES/) |
| DOTHIDEOMYCETES | 1 | [View](classes/DOTHIDEOMYCETES/) |
| PEZIZOMYCETES | 1 | [View](classes/PEZIZOMYCETES/) |
| ASTEROIDEA | 1 | [View](classes/ASTEROIDEA/) |
| NOT ASSIGNED | 1 | [View](classes/NOT-ASSIGNED/) |


## Browse Online

Explore and download individual datasets at **[listbase.org](https://listbase.org/en/science/)**.

## License

[MIT](LICENSE) — Free to use for any purpose.

## Source

IUCN Red List of Threatened Species (iucnredlist.org)

---

Made with data from [ListBase.org](https://listbase.org/en/science/) — Free Reference Tables & Lists
