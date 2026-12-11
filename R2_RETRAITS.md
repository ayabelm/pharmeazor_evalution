# R2: withdrawn products (Aya Belmir, 11/12/2026)

## Summary

Rule R2 ("warn if the product is withdrawn") never fired. It now fires end to end
in the pipeline, with a citable passage carrying the date and the reason, or saying
plainly that they are missing from the source.

This work is built on the current versions of `raisonnement.py` and `pipeline.py`
(11/12/2026). Dounia's changes to R1, R3, R4, R5 and the pipeline's changes
(names with a dosage, R3 equivalence passages, graph context sorted by severity)
are kept as they are.

## Why R2 never fired

1. **Withdrawn products were not in the graph.** `peupler_retraits` only marked
   Medicament nodes that already existed, matched by registration number. The
   1 007 withdrawal rows share **no** registration number with the 863 active
   products: a withdrawal applies to the old number (DOLIPRANE withdrawn under
   392/03 B 005/98/09, active under 201/03 B 007/00/24). So 0 nodes got
   `retire=True`.
2. **Withdrawn brands were refused before R2 ran.** ADVIL is not in the active
   catalogue, so `answer()` replied "Médicament absent du catalogue".
3. **No passage to cite.** The index had no passage about withdrawals.

## Measurements (09/12/2026, checked again by the tests)

| What | Value |
|---|---|
| Rows in `retraits_40molecules.csv` | 1 007 |
| Distinct registration numbers | 1 001 |
| Duplicate numbers | 6 |
| Withdrawn brands | 658 |
| — absent from the active catalogue ("total") | 578 |
| — still active under another presentation ("partiel") | 80 |

**The professor's 1 001 / 1 007 question:** both numbers are right, they count
different things. 1 007 is rows, 1 001 is registration numbers. The 6 duplicates
are the same number listed on both sheets: once in `non_renouveles` without a
date, once in `retraits` with a date (CATAFLAM, AUGMENTIN, ASPEGIC, ENALAPRIL
WINTHROP, TAVANIC ×2). The dated row is kept, and both are stored in the node's
`retraits` list.

**549 rows have an empty date or an empty reason.** The withdrawal is still
reported and the missing date is never invented. `date_final` is the end of the
registration's validity, not a withdrawal date, so it is never used as one.

## What changed

| File | Change |
|---|---|
| `src/pharmeazor/graphe/interactions.py` | `peupler_retraits` creates one Medicament node `RET-<registration_no>` per withdrawn number (1 001), with `origine="retraits"` and `statut_retrait` = `total` / `partiel`. The 863 active products are never modified. New: `texte_retrait` (the citable sentence) and `passages_retraits` (one passage per number). |
| `src/pharmeazor/graphe/raisonnement.py` (Dounia's file: only `regle_r2` replaced, plus 2 import lines) | The previous `regle_r2` stayed silent when the date or the reason was empty, and for `non_renouveles` rows; the task requires reporting the withdrawal without inventing the date. To validate with Dounia. `regle_r2` now searches **by brand**, so an active DOLIPRANE also reports its withdrawn presentations. Three wordings: total, partial ("seule cette présentation est concernée…"), and no date ("date non renseignée dans la source"). New: `marque_retiree_citee` (finds a withdrawn brand in a question, longest name first). R1, R3, R4 and R5 are unchanged. |
| `src/pharmeazor/answer/pipeline.py` | `ids_retires()`: when a name is not in the active catalogue, it is looked up among withdrawn brands, and the question text is checked too (the LLM once extracted "Gespirique" for GEASPIRIQUE). R2 warnings are deduplicated (one per withdrawn product). `avertissements_de_retrait()`: the warning is shown at the top of the answer with its citation, **even when the answer is a refusal**. A warning whose passage is missing from the index is not shown. |
| `scripts/build_retraits_passages.py` | **New.** Writes `data/processed/passages_retraits.jsonl` (1 001 passages). It stops if any count differs from the 09/12 measurements. |
| Script that builds `passages_all.jsonl` | `PROCESSED / "passages_retraits.jsonl"` added to `INPUT_FILES`. |
| `tests/test_r2_retraits.py` | **New.** Unit tests, the 09/12 counts, the 5-brand test, and the 578 / 80 split against the active catalogue. |
| `scripts/essai_r2.py` | **New.** Runs `answer()` on the 5 test questions. |

**Not touched:** retrieval (BM25, embeddings), `generate_answer`, `checks.py`,
`number_guard.py`, and R1, R3, R4, R5.

**To declare:** the warning is added after `run_all`, so `number_guard` does not
check it. It is copied character for character from the indexed passage (same
`texte_retrait` function).

## Result: the 5-brand test (pipeline, 11/12/2026)

| Brand | Case | Warning shown |
|---|---|---|
| ADVIL | total | retiré le 08/05/2011, interdiction d'importation (MSPRH). Shown even though the answer is a refusal (no package leaflet). |
| ADALAT RETARD | total | retiré le 09/07/2015, same reason. The model also answers "Non… retiré" and cites the passage. |
| ACTIGRIP | total | retiré le 08/05/2011, same reason |
| DOLIPRANE | partial | 6 withdrawn presentations, each with "d'autres présentations restent enregistrées". One has "date non renseignée". |
| GEASPIRIQUE | no date, no reason | "enregistrement non renouvelé ; date et motif non renseignés dans la source", no invented date |

**5/5: the warning is shown for all five brands.** The full output is saved in
`eval/r2_cinq_marques.txt`.

DOLIPRANE and GEASPIRIQUE come out as `flagged`. The only check that flags is
the model call budget (162/200). Every content check passes: numbers 5/5
verified, 1 Algerian source cited, no invalid quotation. ADVIL and ACTIGRIP are
`refused` because no leaflet in the corpus gives their dosage; the withdrawal
warning is shown anyway, with its source.