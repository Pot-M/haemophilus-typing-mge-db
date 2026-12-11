# haemophilus-typing-mge-db

A collection of curated, ABRicate-compatible nucleotide databases enabling rapid *in silico* typing of *Haemophilus* spp. (species, *H. influenzae* capsule serotype and biotype,  Non-typeable *H. influenzae* clade pathotypes) and the detection of the main mobile genetic elements (**MGE**) carrying antimicrobial resistance genes (**AMR**), directly from assembled genomes.

---

## Database contents

| Database | Target | n sequences / loci / 100-bp fragments | `--minid` / `--mincov` |
|:---|:---|---:|:---:|
| `HaemoSeq` | *Haemophilus* species identification and *in-silico H. influenzae* serotyping | 77 | 85 / 90 |
| `Patho_typing` | NTHi clade-associated loci | 17 | 90 / 70 |
| `Biotype` | *H. influenzae* biotype-determining loci | 3 | 85 / 85 |
| `blaROB-pB1000` | ROB pB1000 plasmid backbone | 46 | 90 / 90 |
| `blaTEM-pII` | TEM plasmid pII backbone | 43 | 90 / 90 |
| `blaTEM-pIII` | TEM plasmid pIII backbone | 51 | 90 / 90 |
| `blaTEM-pIV` | TEM plasmid pIV backbone | 56 | 90 / 90 |
| `blaTEM-pV` | TEM plasmid pV backbone | 65 | 90 / 90 |
| `ICEHin1056` | ICE*Hin1056*-like structures | 593 | 90 / 90 |
| `pbla` | p*bla* plasmid backbones (cryptic reference) | 42 | 90 / 90 |
| `Ng_pbla` | *N. gonorrhoeae* TEM p*bla* typing scheme | 8 | 70 / 50 |

<sub>FASTA headers follow the ABRicate convention</sub>

---

## Requirements

**ABRicate** (Seemann T, https://github.com/tseemann/abricate) **≥ 1.0.1** and its dependencies — installation instructions available there.

---

## Installation

```bash
git clone https://github.com/<user>/haemophilus-typing-mge-db.git
cd haemophilus-typing-mge-db

cp -r Abricate_DB/* /path/to/abricate/db/   # copy into the ABRicate db directory
abricate --setupdb                          # rebuild BLAST indexes
abricate --list                             # check: all databases should appear
```

---

## Usage

### 1 · *Haemophilus* species identification and *in-silico* serotyping (`HaemoSeq`)

```bash
for f in *.fasta; do
    abricate --db HaemoSeq --minid 85 --mincov 90 \
             --threads 4 --nopath "$f" > "${f%.fasta}.HaemoSeq_8590.tab"
done

abricate --summary *.HaemoSeq_8590.tab > ABRicate_HaemoSeq_8590.tsv \
  && mkdir -p ABRicate_HaemoSeq \
  && mv *.HaemoSeq_8590.tab ABRicate_HaemoSeq/
```

Thresholds: **85 % identity / 90 % coverage**. *Haemophilus* species and *in-silico H. influenzae* serotype are
assigned from the presence/absence pattern of specific loci descriped in reference (1).
This is a simplified implementation of **HaemoSeq** (Diricks M, https://github.com/ngs-fzb/HaemoSeq).

<br>

### 2 · NTHi pathotyping (`Patho_typing`)

```bash
for f in *.fasta; do
    abricate --db Patho_typing --minid 90 --mincov 70 \
             --threads 4 --nopath "$f" > "${f%.fasta}.Patho_typing_9070.tab"
done

abricate --summary *.Patho_typing_9070.tab > ABRicate_Patho_typing_9070.tsv \
  && mkdir -p ABRicate_Patho_typing \
  && mv *.Patho_typing_9070.tab ABRicate_Patho_typing/
```

Thresholds: **90 % identity / 70 % coverage**. Non-typeable *Haemophilus influenzae* (NTHi) clade pathotypes are assigned from the
presence/absence pattern of specific loci described in references (2,3).
The original implementation is available at **Patho_typing** (Mendes I, https://github.com/B-UMMI/patho_typing).

<br>

### 3 · *H. influenzae* biotyping

```bash
for f in *.fasta; do
    abricate --db Biotype --minid 85 --mincov 85 \
             --threads 4 --nopath "$f" > "${f%.fasta}.Biotype_8585.tab"
done

abricate --summary *.Biotype_8585.tab > ABRicate_Biotype_8585.tsv \
  && mkdir -p ABRicate_Biotype \
  && mv *.Biotype_8585.tab ABRicate_Biotype/
```

Thresholds: **85 % identity / 85 % coverage**. *H. influenzae* biotypes are inferred from the
presence/absence pattern of the loci described in references (4,5).

<br>

### 4 · *Haemophilus* plasmid backbones and ICE*Hin1056*-like structures

Detection is performed **fragment by fragment** (100-bp fragments), at
**90 % identity / 90 % coverage** per fragment. This approach is inspired by the one developed for the screening of ColV plasmids in reference (6).



```bash
for DB in blaROB-pB1000 blaTEM-pII blaTEM-pIII blaTEM-pIV blaTEM-pV ICEHin1056; do
    for f in *.fasta; do
        abricate --db "$DB" --minid 90 --mincov 90 \
                 --threads 4 --nopath "$f" > "${f%.fasta}.${DB}_9090.tab"
    done

    abricate --summary *."${DB}"_9090.tab > "ABRicate_${DB}_9090.tsv" \
      && mkdir -p "ABRicate_${DB}" \
      && mv *."${DB}"_9090.tab "ABRicate_${DB}/"
done
```

Presence of a structure is inferred from the **proportion of 100-bp fragments detected**:

| Structure | Fragment cut-off | Rationale |
|:---|:---:|:---|
| `blaROB-pB1000`, `blaTEM-pII` – `pV`, and associated cryptic plasmids (lacking a β-lactamase gene) | **≈ 90 %** | Highly conserved backbones |
| ICE*Hin1056*-like structures | **≈ 60 %** | Greater structural variability (modular gains/losses) |

<br>

### 5 · *Neisseria* β-lactamase plasmid backbones and typing

**pbla plasmid backbone (cryptic)**
```bash
for f in *.fasta; do
    abricate --db pbla --minid 90 --mincov 90 \
             --threads 4 --nopath "$f" > "${f%.fasta}.pbla_9090.tab"
done

abricate --summary *.pbla_9090.tab > ABRicate_pbla_9090.tsv \
  && mkdir -p ABRicate_pbla \
  && mv *.pbla_9090.tab ABRicate_pbla/
```

**Ng_pbla typing scheme (8 loci)**
```bash
for f in *.fasta; do
    abricate --db Ng_pbla --minid 70 --mincov 50 \
             --threads 4 --nopath "$f" > "${f%.fasta}.Ng_pbla_7050.tab"
done

abricate --summary *.Ng_pbla_7050.tab > ABRicate_Ng_pbla_7050.tsv \
  && mkdir -p ABRicate_Ng_pbla \
  && mv *.Ng_pbla_7050.tab ABRicate_Ng_pbla/
```

Given the greater structural variability of *pbla* plasmids documented in
other genera, presence is called at a **≈ 60 % fragment cut-off** and/or detection
of **at least 4 of the 8 loci** of the `Ng_pbla` scheme.

For further plasmid typing, refer to the typing rules described by Elsener *et al.* (7).
Online screening is also available through [PubMLST (*Neisseria* portal)](https://pubmlst.org/organisms/neisseria-spp) (8).

<br>

### 6. Additional screening: AMR genes
AMR genes can also be screened with the public databases bundled with ABRicate (resfinder, card, ncbi, argannot). Run on the same assemblies, this step identifies the contig carrying each resistance determinant, which can then be cross-referenced with the MGE hits detected above (plasmid backbones, ICE*Hin1056*) to assess whether a gene is chromosomal or mobile-element associated.

**Exemple with the ResFinder database** (9)

```bash
for f in *.fasta; do
    abricate --db resfinder --minid 80 --mincov 60 \
             --threads 4 --nopath "$f" > "${f%.fasta}.ResFinder_8060.tab"
done

abricate --summary *.ResFinder_8060.tab > Abricate_ResFinder_8060.tsv \
  && mkdir -p ABRicate_Resfinder \
  && mv *.ResFinder_8060.tab ABRicate_ResFinder/
```

Additional information in **ABRicate** (Seemann T, https://github.com/tseemann/abricate).

---


## Associated database references

All sequences were compiled from public records; accession numbers are given in each FASTA header or, where applicable, refer to the associated reference.

1. **Diricks M, et al.** Whole genome sequencing-based classification of human-related *Haemophilus* species and detection of antimicrobial resistance genes. *Genome Med.* 2022;14(1):13. https://doi.org/10.1186/s13073-022-01017-x — **HaemoSeq** (Diricks M, https://github.com/ngs-fzb/HaemoSeq)
2. **De Chiara M, et al.** Genome sequencing of disease and carriage isolates of nontypeable *Haemophilus influenzae* identifies discrete population structure. *Proc Natl Acad Sci U S A.* 2014;111(14):5439–44. https://doi.org/10.1073/pnas.1403353111
3. **Pinto M, et al.** Insights into the population structure and pan-genome of *Haemophilus influenzae*. *Infect Genet Evol.* 2019;67:126–35. https://doi.org/10.1016/j.meegid.2018.10.025 — **Patho_typing** (Mendes I, https://github.com/B-UMMI/patho_typing)
4. **Nørskov-Lauritsen N.** Classification, identification, and clinical significance of *Haemophilus* and *Aggregatibacter* species with host specificity for humans. *Clin Microbiol Rev.* 2014;27(2):214–40. https://doi.org/10.1128/cmr.00103-13
5. **Slotved HC, et al.** Evaluation of molecular typing for national surveillance of invasive clinical *Haemophilus influenzae* isolates from Denmark. *Front Microbiol.* 2022;13:1030242. https://doi.org/10.3389/fmicb.2022.1030242
6. **Reid CJ, et al.** A role for ColV plasmids in the evolution of pathogenic *Escherichia coli* ST58. *Nat Commun.* 2022 Feb 3;13(1):683. doi: 10.1038/s41467-022-28342-4. https://doi.org/10.1038/s41467-022-28342-4
7. **Elsener TA, et al.** There are three major *Neisseria gonorrhoeae* β-lactamase plasmid variants which are associated with specific lineages and carry distinct TEM alleles. *Microb Genom.* 2023;9(7):mgen001057. https://doi.org/10.1099/mgen.0.001057
8. **Jolley KA, et al.** Open-access bacterial population genomics: BIGSdb software, the PubMLST.org website and their applications. *Wellcome Open Res.* 2018;3:124. https://doi.org/10.12688/wellcomeopenres.14826.1
9. **Bortolaia V, et al.** ResFinder 4.0 for predictions of phenotypes from genotypes. *J Antimicrob Chemother.* 2020 Dec 1;75(12):3491-3500. https://doi.org/10.1093/jac/dkaa345


---

## Citation

Please cite the associated reference and **ABRicate** (Seemann T, https://github.com/tseemann/abricate).

The manuscript describing the proposed screening approach is *in prep*.

