# Research handoff: current v10 breed data audit (2026-12-26)

Scope: MiaWalkApp / Ideme von only. Research evidence for Claude's consolidation; this file does not change runtime data. The authoritative baseline is MiaWalkApp master `app/src/main/assets/breeds.json`, blob `aaf613097472cb416a9678ed68fd97a4e3757cd0`; the review/5.9.1 branch has identical v10 breed data. Public dogwalk-breeds main is still v8, 21 breeds; do not overwrite the signed files. App v10 has 31 breeds and 117 source records. Proposed v11 and thermal evidence are not deployed.

## Coverage, 31 breeds × 10 base traits

| Field | Explicit source | Chosen from source | Estimate | Null / unverified |
|---|---:|---:|---:|---:|
| dailyMinutes (Daily activity target) | 1 | 28 | 0 | 2 |
| coat (Coat length) | 23 | 3 | 0 | 5 |
| density (Coat density) | 11 | 0 | 0 | 20 |
| undercoat (Undercoat) | 13 | 0 | 0 | 18 |
| size (Size) | 23 | 2 | 0 | 6 |
| flatFace (Flat face) | 8 | 2 | 0 | 21 |
| sensitiveTrachea (Tracheal susceptibility) | 4 | 1 | 1 | 25 |
| coldFactor (Cold factor) | 0 | 0 | 7 | 24 |
| heatFactor (Heat factor) | 0 | 0 | 3 | 28 |
| seniorFromYears (Senior age) | 0 | 0 | 13 | 18 |
Totals: 83 source, 36 chosen, 24 estimates, 167 null (310). No omitted trait keys or unresolved source reference IDs identified by inspection. Source/chosen is the database author's evidence tag, not a fresh independent verification of all 117 sources. The two Dachshund variants have separate daily goals, outside this base-table count.

| Breed ID | Null | Estimates | Null traits |
|---|---:|---:|---|
| french_bulldog | 1 | 4 | undercoat |
| labrador_retriever | 3 | 1 | sensitiveTrachea, coldFactor, heatFactor |
| golden_retriever | 5 | 0 | flatFace, sensitiveTrachea, coldFactor, heatFactor, seniorFromYears |
| german_shepherd_dog | 5 | 1 | coat, flatFace, sensitiveTrachea, coldFactor, heatFactor |
| dachshund | 10 | 0 | dailyMinutes, coat, density, undercoat, size, flatFace, sensitiveTrachea, coldFactor, heatFactor, seniorFromYears |
| poodle | 8 | 0 | density, undercoat, size, flatFace, sensitiveTrachea, coldFactor, heatFactor, seniorFromYears |
| beagle | 6 | 1 | undercoat, size, flatFace, sensitiveTrachea, coldFactor, heatFactor |
| rottweiler | 6 | 0 | density, flatFace, sensitiveTrachea, coldFactor, heatFactor, seniorFromYears |
| german_shorthaired_pointer | 7 | 0 | density, undercoat, flatFace, sensitiveTrachea, coldFactor, heatFactor, seniorFromYears |
| bulldog | 4 | 2 | density, undercoat, sensitiveTrachea, coldFactor |
| yorkshire_terrier | 2 | 3 | density, undercoat |
| maltese | 5 | 0 | density, flatFace, coldFactor, heatFactor, seniorFromYears |
| chihuahua | 6 | 1 | coat, density, undercoat, flatFace, heatFactor, seniorFromYears |
| shih_tzu | 3 | 1 | density, coldFactor, heatFactor |
| akita_inu | 4 | 1 | flatFace, sensitiveTrachea, heatFactor, seniorFromYears |
| whippet | 5 | 1 | undercoat, size, sensitiveTrachea, heatFactor, seniorFromYears |
| staffordshire_bull_terrier | 7 | 1 | density, undercoat, size, flatFace, sensitiveTrachea, coldFactor, heatFactor |
| jack_russell_terrier | 8 | 0 | coat, density, undercoat, flatFace, sensitiveTrachea, coldFactor, heatFactor, seniorFromYears |
| pug | 5 | 1 | density, undercoat, sensitiveTrachea, coldFactor, heatFactor |
| boxer | 5 | 1 | density, undercoat, sensitiveTrachea, coldFactor, heatFactor |
| siberian_husky | 3 | 1 | sensitiveTrachea, heatFactor, seniorFromYears |
| border_collie | 6 | 0 | coat, flatFace, sensitiveTrachea, coldFactor, heatFactor, seniorFromYears |
| english_cocker_spaniel | 7 | 1 | density, undercoat, size, flatFace, sensitiveTrachea, coldFactor, heatFactor |
| bichon_frise | 7 | 0 | density, undercoat, flatFace, sensitiveTrachea, coldFactor, heatFactor, seniorFromYears |
| pomeranian | 4 | 0 | flatFace, coldFactor, heatFactor, seniorFromYears |
| dobermann | 6 | 1 | density, undercoat, flatFace, sensitiveTrachea, heatFactor, seniorFromYears |
| slovak_cuvac | 5 | 0 | dailyMinutes, sensitiveTrachea, coldFactor, heatFactor, seniorFromYears |
| cavalier_king_charles_spaniel | 6 | 1 | density, undercoat, flatFace, sensitiveTrachea, coldFactor, heatFactor |
| australian_shepherd | 6 | 0 | density, flatFace, sensitiveTrachea, coldFactor, heatFactor, seniorFromYears |
| bernese_mountain_dog | 6 | 1 | density, undercoat, flatFace, sensitiveTrachea, coldFactor, heatFactor |
| miniature_schnauzer | 6 | 0 | density, flatFace, sensitiveTrachea, coldFactor, heatFactor, seniorFromYears |

## Priority research / review

1. **Thermal factors**: all 10 populated heat/cold numbers are explicitly estimates; 23 breeds have neither factor, 29 have at least one missing. Do not equate epidemiological odds or coat description with a calibrated multiplier or a safe walking time. Current engine uses a general factor for null; keep conservative safety gates. Study evidence for 21/31 breeds including the reference Labrador (Cocker Spaniel study label provisionally mapped), 25 breeds with qualitative cold indicators, 10 with BOAS group information, and 7 with clinical tracheal susceptibility observations (Toy Poodle only for generic poodle). See `thermal-airway-evidence.v11.json`; this is evidence, not runtime coefficients.
2. **Airway:** 21 flatFace values missing and 25 sensitiveTrachea values missing; anatomical phenotype, BOAS and tracheal collapse are different. The current Yorkshire Terrier flatFace=false is chosen from heat-illness research, not a head-shape standard. The Royal Kennel Club describes the skull and muzzle in its [Yorkshire Terrier standard](https://www.royalkennelclub.com/breed-standards/toy/yorkshire-terrier); it does not by itself establish the dog's individual respiratory risk. Reconsider evidence categorization; do not infer anatomy from absence of a significant risk association. French Bulldog sensitiveTrachea=false is an undocumented estimate: pending v11 returns it to unknown. Pug susceptibility is supported by [clinical review](https://todaysveterinarypractice.com/respiratory-medicine/tracheal-collapse); v11 proposes true. Maltese flag gets clinical support, not just case counts. Do not treat unknown or absent statistical association as no risk.
3. **Cold & coat**: 20 density, 18 undercoat, 5 coat length and 6 size values unknown. [Cornell winter guidance](https://www.vet.cornell.edu/departments-centers-and-institutes/riney-canine-health-center/health-info/winter-safety-tips) supports qualitative cold-risk factors, not numerical walk thresholds. [EFSA review](https://doi.org/10.2903/j.efsa.2023.8213) addresses housing, not outdoor walk cutoffs. In app 5.9.5 size/coat are not direct duration inputs; density and undercoat are largely clothing/tip inputs. Avoid filling them with thermal coefficients.
4. **Senior:** 18/31 null, all 13 populated are estimates. [AAHA senior guidance](https://www.aaha.org/resources/2023-aaha-senior-care-guidelines-for-dogs-and-cats/defining-the-senior-patient/) defines the stage in terms of the last quarter of expected lifespan and notes variation rather than prescribing a fixed age. [Teng et al. 2022 Table 3](https://www.nature.com/articles/s41598-022-10341-6.pdf#page=6) explicitly gives life expectancy at birth: Jack Russell 12.72 y (N=1620), Border Collie 12.10 (N=942), Husky 9.53 (N=154; not expressly Siberian), Chihuahua 7.91 (N=458). These are population observations, not age cutoffs. The [McMillan 2024 corrected Figure 3](https://www.nature.com/articles/s41598-024-59331-w.pdf) reports a different measure (median survival), including Border Collie 13.1 and Pug 11.6; do not mix measures or cherry-pick by convenience. No less cautious senior threshold without documented review.
5. **Daily goal**: 29 populated, only 1 explicitly sourced as selected value and 28 chosen. Dachshund base null has separate standard and miniature goals; Slovak Cuvac remains genuinely unknown. Poodle aggregates size varieties and does not have runtime variants. Beagle example: [PDSA breed page](https://www.pdsa.org.uk/pet-help-and-advice/looking-after-your-pet/puppies-dogs/medium-dogs/beagle) has minimum 60 min in the overview and at least 90 min in the exercise text (rechecked 2026-12-26); [RKC](https://www.royalkennelclub.com/search/breeds-a-to-z/breeds/hound/beagle) says up to 60 min. Keep explicit source disagreement; never portray the 60 min choice as a science-based mandatory target. Review source scope for German Pointer and Poodle.
6. Five estimates have no trait-level source or note: French Bulldog sensitiveTrachea=false, cold=1, heat=1; Yorkshire Terrier cold=1.1 and heat=0.8. The neutral 1 is an app reference point, not scientific validation. Existing v11 draft adds context and removes unsupported trachea=false; leave final consolidation to Claude.
7. App's `BreedFile` propagates only estimates in dailyMinutes/coldFactor/heatFactor to the `estimated` flag. Senior estimates are invisible to this flag; currently the other gaps prevent high confidence anyway. This is a review observation, not a request for immediate code changes.

## Handoff rule
Consolidate only from current master assets, not from stale signed v8 or a previous draft. Review both v11 research files against this baseline. Keep raw research separate from runtime data. No changes to app, coefficients, schemas, signed publication, or new features without owner approval. Do not rerun previous tests merely to read this report.
