# Follow-up evidence for breed data v11 – lifespan, coat and anatomy

Research-only handoff, 2026-12-26. Base: MiaWalkApp/master `app/src/main/assets/breeds.json`, dataVersion 10 (blob `aaf613097472cb416a9678ed68fd97a4e3757cd0`). Read MiaWalkApp/docs/BREEDS.md first. Companion to AUDIT-master-v10.md, thermal-airway-evidence.v11.json and breeds.v11.draft.json in this branch. No app, release JSON, signatures, algorithm, or existing candidate file modified. The observations below are for consolidation, not automatic runtime values.

## 1. Lifespan: original published breed-level statistics

**Source:** McMillan et al., *Longevity of companion dog breeds: those at risk from early death*, Scientific Reports 14, 531 (2024). UK dataset: 584,734 dogs, 284,734 deceased, 155 breeds. https://doi.org/10.1038/s41598-023-50458-w ; author correction https://doi.org/10.1038/s41598-024-59331-w . Direct Dogs Trust table: https://www.dogstrust.org.uk/downloads/life-expectancy-breeds-table-2024.pdf . Use the table's MEDIAN, 95% confidence interval and denominators, not an arithmetic mean from the figure. These data are cohort statistics, not an individual prognosis or a clinically validated exercise threshold.

AAHA 2023 senior-care guidelines (https://www.aaha.org/wp-content/uploads/2022/12/2023-aaha-senior-care-guidelines-for-dogs-and-cats.pdf, p. 2; https://www.aaha.org/resources/2023-aaha-senior-care-guidelines-for-dogs-and-cats/defining-the-senior-patient/) describe the senior stage as the final quarter of expected lifespan and emphasize that dogs have no universal senior age. Arithmetic floors below are only illustrations (floor(0.75 × median)), not a recommendation to change seniorFromYears. Preserve evidence=estimate if a derived threshold is proposed. Do not automatically postpone the current general eight-year precaution or replace earlier breed-specific values.

| v10 breed ID | Cohort label | Median years | 95% CI | All dogs N | Deceased N | v10 seniorFromYears | Illustrative floor |
|---|---|---:|---|---:|---:|---:|---|
| french_bulldog | French Bulldog | 9.8 | 9.4 - 10.1 | 11821 | 2495 | 7 | 7 (illustrative) |
| labrador_retriever | Labrador Retriever | 13.1 | 13.0 - 13.1 | 43428 | 16155 | 8 | 9 (illustrative) |
| golden_retriever | Golden Retriever | 13.2 | 13.1 - 13.2 | 11506 | 4252 | null | 9 (illustrative) |
| german_shepherd_dog | German Shepherd Dog | 11.3 | 11.3 - 11.4 | 19908 | 10773 | 7 | 8 (illustrative) |
| dachshund | Dachshund | 13.2 | 13.0 - 13.5 | 2305 | 926 | null | 9 (illustrative) |
| poodle | Poodle | 14.0 | 13.8 - 14.1 | 6427 | 2399 | null | 10 (illustrative) |
| beagle | Beagle | 12.5 | 12.3 - 12.7 | 4678 | 1552 | 7 | 9 (illustrative) |
| rottweiler | Rottweiler | 10.6 | 10.4 - 10.7 | 6275 | 3442 | null | 7 (illustrative) |
| german_shorthaired_pointer | German Shorthaired Pointer | 13.4 | 13.3 - 13.6 | 3313 | 947 | null | 10 (illustrative) |
| bulldog | Bulldog | 9.8 | 9.7 - 10.0 | 11065 | 4743 | 7 | 7 (illustrative) |
| yorkshire_terrier | Yorkshire Terrier | 13.3 | 13.3 - 13.4 | 14579 | 9509 | 9 | 9 (illustrative) |
| maltese | Maltese | 13.1 | 12.6 - 13.5 | 2021 | 666 | null | 9 (illustrative) |
| chihuahua | Chihuahua | 11.8 | 11.5 - 11.9 | 10788 | 3848 | null | 8 (illustrative) |
| shih_tzu | Shih Tzu | 12.8 | 12.6 - 12.9 | 12007 | 5894 | 8 | 9 (illustrative) |
| akita_inu | Akita | 11.4 | 11.1 - 11.6 | 3828 | 2358 | null | 8 (illustrative) |
| whippet | Whippet | 13.4 | 13.2 - 13.7 | 4971 | 1483 | null | 10 (illustrative) |
| staffordshire_bull_terrier | Staffordshire Bull Terrier | 12.0 | 12.0 - 12.1 | 36216 | 25332 | 8 | 9 (illustrative) |
| jack_russell_terrier | Jack Russell Terrier | 13.3 | 13.2 - 13.3 | 19166 | 13497 | null | 9 (illustrative) |
| pug | Pug | 11.6 | 11.4 - 11.8 | 10026 | 2782 | 8 | 8 (illustrative) |
| boxer | Boxer | 11.3 | 11.3 - 11.5 | 11294 | 5925 | 7 | 8 (illustrative) |
| siberian_husky | Siberian Husky | 11.9 | 11.7 - 12.0 | 4453 | 1947 | null | 8 (illustrative) |
| border_collie | Border Collie | 13.1 | 13.0 - 13.2 | 12917 | 7969 | null | 9 (illustrative) |
| english_cocker_spaniel | English Cocker Spaniel | 13.3 | 13.2 - 13.3 | 26303 | 7584 | 8 | 9 (illustrative) |
| bichon_frise | Bichon Frise | 12.5 | 12.3 - 12.7 | 5902 | 2900 | null | 9 (illustrative) |
| pomeranian | Pomeranian | 12.2 | 12.0 - 12.5 | 2941 | 1170 | null | 9 (illustrative) |
| dobermann | Doberman Pinscher | 11.2 | 11 - 11.5 | 3531 | 1623 | null | 8 (illustrative) |
| slovak_cuvac | Not in cohort | — | — | — | — | null | — |
| cavalier_king_charles_spaniel | Cavalier King Charles Spaniel | 11.8 | 11.7 - 11.9 | 13782 | 6879 | 7 | 8 (illustrative) |
| australian_shepherd | Australian Shepherd | 13.7 | 12.8 - 14.6 | 224 | 62 | null | 10 (illustrative) |
| bernese_mountain_dog | Bernese Mountain Dog | 10.1 | 9.8 - 10.4 | 1116 | 449 | 6 | 7 (illustrative) |
| miniature_schnauzer | Miniature Schnauzer | 13.3 | 13.2 - 13.5 | 7693 | 1977 | null | 9 (illustrative) |

**Coverage:** 30/31 records have at least a corresponding cohort label; 17/18 currently null senior fields have candidate population observations (including provisional/aggregate labels). This is not 17 verified cutoffs.

Mapping caveats:
- Akita: study label is unqualified; do not assume exclusively Japanese Akita Inu vs other Akita classification.
- Poodle: size variety unspecified; important because profiles may cover different sizes.
- Dachshund: unqualified cohort 13.2 median; separate Miniature Dachshund cohort 14.0 (95% CI 13.7–14.2, N=7,342, deceased=1,655). Do not combine without an appropriate analysis or apply one cohort to every variety.
- Doberman Pinscher is a spelling/naming synonym of Dobermann; English Cocker is explicitly identified separately from American Cocker.
- Australian Shepherd sample is smaller (224 total, 62 deceased); respect the wider CI.
- Slovak Cuvac: no corresponding row. Royal Canin breed profile https://www.royalcanin.com/us/dogs/breeds/slovak-cuvac reports a descriptive 11–13-year range; a 2009 breed-club-hosted article https://www.slovensky-cuvac.cz/images/stories/clanky/2009-04-pes_a_macka-slovensky_cuvac-clanek.pdf p. 7 mentions dogs often reaching 12–13 years. Neither supplies a transparent population sample / survival method. Preserve as secondary qualitative observations only and keep senior threshold unresolved.

### Do not conflate population statistics
Teng et al. 2022 https://doi.org/10.1038/s41598-022-10341-6 (Table 3) is a UK primary-care life-table estimate at birth, not the same measure/cohort as the Dogs Trust median. Examples (Teng vs McMillan): French Bulldog 4.53 vs 9.8 years; Chihuahua 7.91 vs 11.8; Pug 7.65 vs 11.6. Disagreement demands explicit source selection, not averaging, silent replacement or claiming that all dates are validated. In particular retain the current conservative treatment of senior risks unless separately reviewed.

## 2. Coat / undercoat: verified source observations

All entries below address gaps or uncertainties in v10. Breed standards describe the ideal phenotype, not every dog. Physical density is not directly equivalent to thermal insulation.

| Breed ID | Source observation | Candidate handling |
|---|---|---|
| french_bulldog | FCI standard 101 (2023), p. 6: short, smooth coat explicitly lacks undercoat. | **undercoat=false**, breed-standard observation, owner condition may differ. |
| bichon_frise | FCI standard 215 (2016), p. 6: curled outer layer with a soft dense undercoat. | **undercoat=true**. Store description; do not equate density or clipped/groomed coat to an insulating coefficient. |
| bernese_mountain_dog | AKC breed profile, Grooming; outer coat with woolly undercoat. FCI 45 (p. 5) describes long coat, not undercoat explicitly. | **undercoat=true** supported by AKC. |
| dobermann | FCI 143 (2015), p. 6 excludes undercoat; Royal Kennel Club permits subtle undercoat on neck. | Preserve null for universal undercoat; retain both regional standards and qualify which applies. |
| dachshund | FCI 148 (2022), pp. 6–10 recognizes smooth, wire and long coats; wire coat requires undercoat, other variants not resolved by this document. | Keep generic undercoat null; evidence is variant-specific, do not add a variant picker or new schema without Andy's approval. |
| german_shorthaired_pointer | FCI 119 (2001), p. 6 describes a short dense hard coat, does not explicitly establish presence/absence of undercoat. | Keep undercoat null, avoid translating fibre density directly into THICK insulation. |
| boxer | FCI 144, p. 7 describes short hard glossy coat; undercoat unstated. | Keep undercoat null. |

Primary sources:
- French Bulldog: https://www.fci.be/Nomenclature/Standards/101g09-en.pdf
- Bichon Frise: https://www.fci.be/Nomenclature/Standards/215g09-en.pdf
- Bernese Mountain Dog: https://www.akc.org/dog-breeds/bernese-mountain-dog/ and https://www.fci.be/Nomenclature/Standards/045g02-en.pdf
- Dobermann: https://www.fci.be/Nomenclature/Standards/143g02-en.pdf and https://www.royalkennelclub.com/breed-standards/working/dobermann/
- Dachshund: https://www.fci.be/Nomenclature/Standards/148g04-en.pdf
- German Shorthaired Pointer: https://www.fci.be/Nomenclature/Standards/119g07-en.pdf
- Boxer: https://www.fci.be/Nomenclature/Standards/144g02-en.pdf

## 3. Anatomy and respiratory risk must remain separate
Existing thermal-airway-evidence.v11.json covers the airway/heat literature already. Additional morphology observations:
- Beagle: FCI 161, standard dated 06.10.2026, describes approximately equal division of the head by the stop. https://www.fci.be/Nomenclature/Standards/161g06-en.pdf . Consider a breed-standard non-flat anatomy observation, not a measured individual CFR or a clinical negative BOAS result.
- English Cocker Spaniel: FCI 5, standard describes the stop halfway between nose and occiput and a square muzzle. https://www.fci.be/Nomenclature/Standards/005g08-en.pdf . Consider an anatomical non-flat observation; do not transfer American Cocker results.
- Packer et al. 2015, https://doi.org/10.1371/journal.pone.0137496, measures individual craniofacial ratio and shows the relevance of facial shortening to BOAS. This does not establish a safe numerical heat limit or a diagnosis for every dog in a breed.
- Yorkie: UKC standard describes a proportionate muzzle (https://www.ukcdogs.com/breed-standards/yorkshire-terrier); this is separate evidence from Hall's epidemiological heat findings and does not undo tracheal vulnerability. No new clinical negative claim.

IMPORTANT: v10 flatFace sometimes conflates conformation with risk. Preserve the current conservative runtime semantics until Claude has checked how the boolean affects the risk engine. A non-flat standard is not evidence that the dog has no breathing problem.

## 4. Consolidation boundary
- Candidate additions: three direct breed-standard undercoat observations; lifespan evidence for 30/31 records plus a lower-quality descriptive source for Slovak Cuvac; variant/regional conflicts; further morphology evidence.
- Leave precise cold/heat coefficients and absolute breed-specific temperature stops unresolved. Neither breed standard, life expectancy, population odds ratio nor the above head shape evidence calibrates an individual dog's safe walk length.
- Retain explicit nulls and distinguish observation, estimate, chosen fallback, and source. Do not overwrite pre-existing source IDs/notes; de-duplicate by source and exact breed/variant.
- No new UI, features, algorithm changes, data publication, signing, production edits, build, or full test suite is authorized by this research handoff. Claude should prepare a concise consolidated proposal and list what would change safety behavior for Andy's approval before implementation.

