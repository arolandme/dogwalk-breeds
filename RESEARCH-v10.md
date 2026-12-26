# Breed data version 10 – research draft (2026-12-26)

**Scope:** Mia Walk / Ideme von / Let's Go Out only. This is an unsigned candidate, not a production release. The app still fetches the signed `breeds.json` and `breeds.sig` on main. Do not replace either of them until this draft is reviewed and signed with the existing key.

Base: MiaWalkApp master bundled data version 9, 21 breeds; public dogwalk-breeds main was v8 at preparation time. No non-null trait values from v9 and no Dachshund variants were changed. Version 10 preserves schema 1 and adds ten breed IDs.

## New breed entries

| Breed | Stable ID / requested look | Whole-day activity goal (min) | Non-null traits |
|---|---|---:|---:|
| Border Collie | `border_collie` | 120 | 4/10 |
| English Cocker Spaniel | `english_cocker_spaniel` | 60 | 3/10 |
| Bichon Frise | `bichon_frise` | 30 | 3/10 |
| Pomeranian | `pomeranian` | 30 | 6/10 |
| Dobermann | `dobermann` | 120 | 3/10 |
| Slovak Cuvac | `slovak_cuvac` | Not verified | 5/10 |
| Cavalier King Charles Spaniel | `cavalier_king_charles_spaniel` | 60 | 4/10 |
| Australian Shepherd | `australian_shepherd` | 120 | 4/10 |
| Bernese Mountain Dog | `bernese_mountain_dog` | 60 | 3/10 |
| Miniature Schnauzer | `miniature_schnauzer` | 60 | 5/10 |

Goals are defaults for healthy adults and whole-day activity, not single walks. They use the conservative endpoint from Royal Kennel Club/PDSA when available; the Cuvac has no selected minute value because its confirmed standards do not provide one. Unknown values retain existing app fallback. No new numeric heat or cold factor was guessed.

## Existing breed research

- `labrador_retriever.density`: "THICK" (source)
- `golden_retriever.density`: "THICK" (source)
- `german_shepherd_dog.density`: "THICK" (source)
- `beagle.density`: "THICK" (source)
- `shih_tzu.density`: "THICK" (source)
- `akita_inu.density`: "THICK" (source)
- `rottweiler.coat`: "MEDIUM" (source)
- `labrador_retriever.seniorFromYears`: 8 (estimate)
- `staffordshire_bull_terrier.seniorFromYears`: 8 (estimate)
- `shih_tzu.seniorFromYears`: 8 (estimate)
- `beagle.seniorFromYears`: 7 (estimate)
- `pug.seniorFromYears`: 8 (estimate)
- `golden_retriever.heatFactor`: research note; stays unverified
- `pug.heatFactor`: research note; stays unverified
- `staffordshire_bull_terrier.flatFace`: research note; stays unverified
- `chihuahua.flatFace`: research note; stays unverified
- `jack_russell_terrier.seniorFromYears`: research note; stays unverified
- `chihuahua.seniorFromYears`: research note; stays unverified
- `siberian_husky.seniorFromYears`: research note; stays unverified

The source index grew from 88 to 119 records. Older sources were retained rather than individually re-audited. Source references and short evidence notes are stored on each trait. Primary material checked includes breed standards and catalogue pages of the Royal Kennel Club, PDSA breed pages, FCI standard 142, UKC, AKC, Cornell, AVMA senior-pet guidance, Teng et al. 2022 Table 3, corrected McMillan et al. 2024 Figure 3, RVC heat-related illness guidance and the Cambridge 2026 BOAS study. Population-level heat illness risk does not validate temperature multipliers; leave these fields unset. Senior thresholds are cautious heuristics derived from population estimates as in v9, not validated individual cutoffs. The draft must be reviewed before publication; in particular, age defaults and breed-coat categories should be checked against algorithm behavior.

## Validation & app handoff

- JSON parsed successfully.
- Schema-1 constraints checked against the existing BreedFile.kt rules (unique IDs/aliases, required fields, source references, evidence labels, enums, numeric limits, variants, and file size).
- All 21 original IDs, their previous non-null traits and Dachshund variants preserved.
- Android/Kotlin unit tests and APK build were not run in this data-only preparation.
- Each new `look` uses its stable ID. A version without custom artwork will use the existing generic fallback. Add matching drawings and mapping in MiaWalkApp for these IDs; retain support for all prior IDs.
- The app/project developer should copy the reviewed candidate into `app/src/main/assets/breeds.json`, run BreedFileTest and CanineWalkingEngineTest (plus regression/visual checks), and use the existing signing script to publish the final `breeds.json` and matching `breeds.sig` together. Do not commit the signing private key. A data-only update can use the existing downloadable schema; the new custom drawings require an app release (minor version bump for new supported illustrations).
- Never merge an unsigned file over the production signed pair. This draft uses a separate path specifically to avoid disrupting existing users.
