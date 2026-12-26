# Breed data v11: consolidated proposal

Claude, 2026-12-26. Base: `MiaWalkApp`, `app/src/main/assets/breeds.json`, data version 10, blob `aaf61309`. This is a proposal.
No data, app code, signature or published file was changed.

It replaces nothing. It brings together `AUDIT-master-v10.md`, `RESEARCH-lifespan-coat-v11.md`, `thermal-airway-evidence.v11.json`
and `breeds.v11.draft.json`. The coverage table of the audit was counted again from the v10 file and is right
(83 source, 36 chosen, 24 estimates, 167 null).

"Read again" means Claude opened the source on 2026-12-26 for this proposal.

## 1. Changes the owner has to approve

These three can be seen in the app. None makes a walk longer or a warning milder.

| | Breed, trait | v10 | v11 | Kind | Source | What changes in the app |
|---|---|---|---|---|---|---|
| A1 | Rottweiler, `seniorFromYears` | null (general 8) | 7 | **estimate** | Dogs Trust table: median 10.6 years (95 % CI 10.4-10.7), read again. 0.75 × 10.6 = 7.95, rounded down as in v9 | The careful rules for old dogs begin one year earlier. At the age of 8: 5 % shorter walks and daily goal, heat and cold count 0.6 °C stricter |
| A2 | Pug, `sensitiveTrachea` | null | true | **source** | Today's Veterinary Practice, Tracheal Collapse, read again: Pugs are commonly affected | The tip about a harness can appear. The length of a walk stays |
| A3 | French Bulldog, `sensitiveTrachea` | false (estimate without a source) | null | **unverified** | No source says that the breed is free of it | The profile asks about a cough. Only the owner's answer "yes" makes the advice stricter |

A1 is close to the line: the upper end of the interval (10.7) gives 8.03. The rule of v9 rounds down and takes the more careful age.

A2: the source speaks of collapse in the chest and lower airways of the Pug, less of the neck. It supports the susceptibility, not a
number and not a diagnosis.

## 2. Changes without any effect today

| | Breed, trait | v10 | v11 | Kind | Source, read again |
|---|---|---|---|---|---|
| B1 | French Bulldog, `undercoat` | null | false | source | FCI 101 (2023): "without undercoat" |
| B2 | Bichon Frise, `undercoat` | null | true | source | FCI 215 (2016): a soft, dense undercoat |
| B3 | Beagle, `flatFace` | null | false | source | FCI 161 (2026): the stop divides the head as equally as possible |
| B4 | English Cocker Spaniel, `flatFace` | null | false | source | FCI 5 (2026): the stop is midway between nose and occiput |
| B5 | Yorkshire Terrier, `flatFace` | false (chosen) | null | unverified | v10 took it from a heat study. That says nothing about the shape of the head |
| B6 | Maltese, `sensitiveTrachea` | true (chosen) | true | source | Today's Veterinary Practice, Breed-Specific Respiratory Disease: Maltese is named |
| B7 | Bernese Mountain Dog, `undercoat` | null | true | source | FCI, illustrated standard 45 of the Swiss club (2020): "long top coat and undercoat must be present" |

Why nothing changes: the engine uses the undercoat only together with a thick `density`, which is null for the Bichon and the Bernese and THIN for the
French Bulldog. It reads `flatFace` only when it is `true`. If somebody later fills in `density` THICK for one of these two, the app
stops offering it a coat between 3 and 10 °C felt, so that would need approval of its own.

B7 was left out at first, because FCI 45 names "double coat (Stockhaar)" as a disqualifying fault. ChatGPT found the illustrated
standard. It names the same fault and still requires an undercoat under the long top coat, so the two do not contradict each other.

`flatFace` false describes the head in the standard. It never means that a dog breathes without trouble.

**Notes.** The ten cold and heat numbers get one short sentence each: "Our estimate, not a validated factor of temperature or walking
time." The numbers stay.

## 3. Left out, and why

- **Senior ages of 9 and 10** from the table of illustrative floors. They would begin the careful rules later than today (general 8, or an
  earlier age of the breed). Rejected for all breeds.
- **Senior age 8** for Akita Inu, Dobermann, Siberian Husky and Chihuahua. It equals the general value, so it adds an estimate and no use.
- **Poodle, `sensitiveTrachea`.** Sources name the Toy Poodle only and the app does not know the size. It stays null; the draft's note is fine.
- **Dobermann, `undercoat`.** FCI 143 does not allow it, the Royal Kennel Club accepts a little on the neck. It stays null.
- **Instructions inside notes** of the draft ("Review actual engine behavior before changing"). Notes in the data describe the value only.
- **Raised `version` of breeds** whose values and notes end up the same as in v10.

## 4. Observations that stay research

They support the direction of what the app does. None is a safe temperature, a duration or a multiplier.

| Observation | Coverage | State |
|---|---|---|
| Heat illness, two studies of Hall 2020 | 21 breeds, Labrador is the reference | The French Bulldog and Bulldog numbers match those checked for v7. The other rows were not read again |
| BOAS groups, Cambridge study | 10 breeds | Used in v4 and v10. Not read again |
| Tracheal collapse, Kim 2024 | 110 sick dogs | Counts of cases, not a risk of a breed |
| Median lifespan, McMillan 2024 / Dogs Trust | 30 breeds, not the Slovak Cuvac | 13 rows read again, all match. "Akita", "Poodle" and "Dachshund" are wider labels than ours |
| Cold indicators, Cornell | 25 breeds | A conclusion from our own traits, not new evidence |

Higher odds of heat illness for Pug, Cavalier and Golden Retriever change nothing: their `heatFactor` is null, so they already have the
strict general value of 1.0.

## 5. Unresolved gaps after v11

| Trait | Null in v10 | Null in v11 |
|---|---:|---:|
| `heatFactor` | 28 | 28 |
| `sensitiveTrachea` | 25 | 25 |
| `coldFactor` | 24 | 24 |
| `flatFace` | 21 | 20 |
| `density` | 20 | 20 |
| `seniorFromYears` | 18 | 17 |
| `undercoat` | 18 | 15 |
| `size` | 6 | 6 |
| `coat` | 5 | 5 |
| `dailyMinutes` | 2 | 2 |
| Together | 167 | 162 |

Open questions for a vet:

1. **Cold and heat numbers.** All ten are our estimates. No source gives a number that could replace them.
2. **Senior age of the Chihuahua and the Husky.** The two lifespan studies disagree: 7.91 against 11.8 years and 9.53 against 11.9. The life
   tables would give 5 and 7, the other study 8. The table says only "Husky". Until this is settled, the general 8 stays.
3. **Slovak Cuvac.** No source for the daily minutes and no population data on lifespan.

## 6. After approval

Write the approved rows into `breeds.json` of the app as data version 11, add the new sources once each (`tvp_tracheal_collapse`,
`tvp_breed_respiratory`, five FCI standards and the Dogs Trust table if A1 is approved), add a chapter to `docs/BREEDS.md`, and run only `BreedFileTest` and
`CanineWalkingEngineTest`. The public file is still version 8. Signing and publishing it needs a separate yes from the owner.
