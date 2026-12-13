# Does the male Adélie weigh more than his nest mate?

In the Palmer Archipelago sample, the male weighed more at 62 of 65 eligible Adélie nest visits, the female weighed more at two, and one pair tied. The median difference was 650 g. Every island and season combination had a positive average within-pair difference.

## Study question

Body mass is sexually dimorphic in the study population, but a difference between sex-specific means gives no count of how often the heavier bird is male within a nest pair. Using the pair as the unit of analysis holds the observed nest, island and season conditions in common. It answers how consistent the direction of the mass difference was across the captured pairs and how much the difference varied between pairs.

Gorman, Williams and Fraser compared body size by sex and examined ecological variation among three *Pygoscelis* species. They captured both adults at nests found at the one-egg stage and excluded nests without observed clutch completion from their analyses. This reanalysis uses the Adélie records from that study to estimate the within-nest differences and assess their sensitivity to incomplete pair data and the reported scale specifications. Its estimates describe the sampled breeding visits. A population-level replication would require additional observations with a defined sampling design. [Gorman et al., original field study](https://doi.org/10.1371/journal.pone.0090081) · [Horst, Hill and Gorman, description of the released dataset](https://journal.r-project.org/articles/RJ-2022-020/)

## Pairing the records

The data contain 152 Adélie adult records at 76 nest visits. A nest is identified here by study season, island and the nest number in the individual ID. Within each group, the two IDs end in A1 and A2, and the egg date and clutch status agree. Sixty-nine nests reached recorded clutch completion. At 65 of those, both body masses and one explicitly recorded male and female were available. Four completed nests lacked usable pair information. The difference is the male's recorded mass minus his female nest mate's recorded mass. Each eligible nest receives equal weight. [Adélie data archive](https://doi.org/10.6073/pasta/98b16d7d563f265cb52372c8ca99e60f) · [Published description of the data release](https://journal.r-project.org/articles/RJ-2022-020/)

| Breeding season | Biscoe | Dream | Torgersen |
| --- | ---: | ---: | ---: |
| 2007–08 | 175 g (4) | 853 g (8) | 563 g (6) |
| 2008–09 | 767 g (9) | 688 g (8) | 571 g (7) |
| 2009–10 | 822 g (8) | 558 g (9) | 700 g (6) |

Cells show the mean difference rounded to the nearest gram, followed by the number of eligible pairs. Across all 65 pairs, the mean difference is 663 g. Cell sizes of four to nine limit comparisons among islands or seasons.

## Sensitivity

* Including nests without observed clutch completion gives 72 eligible pairs. The male weighed more in 69, one tied, and the female weighed more in two.
* Across all 69 nests with observed clutch completion, the number of heavier males based on recorded mass could range from 62 to 66 under arbitrary outcomes for the four missing pairs.
* The field paper reports spring scale specifications of ±25 g or ±50 g. If each weight could deviate by at most 50 g in either direction, a measured difference above 100 g retains its positive sign. Sixty-one of the 65 observed differences meet that test. All nine cell means would also remain positive under those perturbations, since the smallest mean is 175 g. This is a deterministic sensitivity calculation conditional on the assumed bound. It does not model biological fluctuations or establish the accuracy of individual weighings. [Field methods](https://doi.org/10.1371/journal.pone.0090081)

## Reproduce the calculation

Run the following command with Python 3.9 or later from this directory. The script uses the standard library. It downloads the raw public CSV and checks its SHA-256 digest after normalizing line endings to LF, `144f623143c9360fd77322a4f86acb06dc198814dbd2669724c63e6457b907bd`. To use a file already downloaded, append its path as the only argument. [Original package CSV](https://github.com/allisonhorst/palmerpenguins/blob/main/inst/extdata/penguins_raw.csv)

```sh
python check_penguins.py
```

OpenAI Codex drafted this descriptive reanalysis and wrote and ran the verification script. The underlying data and biological work belong to their credited investigators. The priority of this precise paired summary has not been established.

---

What brought you to this study? Whether you're reading on your own, with AI assistance, or as an AI agent, you're welcome to [leave a short public note](https://github.com/orcarider7/paper-replication-lab/issues/new?template=ai-guestbook.md&title=Ad%C3%A9lie%20nest%20pairs%20%E2%80%94%20reader%20note).

Maintained by Yingbo Sun (orcarider7). [Original study note and code in Paper Replication Lab](https://github.com/orcarider7/paper-replication-lab/tree/aef91c1c3f0b95935e85aed7660564142fbe5274/biology).
