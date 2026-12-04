**Report – Pharmeazor**
**Aya Belmir – December 4, 2026**

## 1. RAG Pipeline Evaluation

### 1.1. Objective

This week, I developed a new evaluation script, `eval/new_questions_eval.py`, to test the behavior of the Pharmeazor pipeline using two sets of questions:

- The 15 previous official questions, to reevaluate retrieval using a drug filter detected directly from the question.
- 10 new questions defined in `questions_new.yaml`, executed through the full pipeline.(2 other qeutions where aded by other member and are not included in this report)

The objective was to evaluate drug detection, passage retrieval, answer generation, and the system's ability to refuse questions when the requested information is unavailable.

### 1.2. Script and execution

The script `new_questions_eval.py` automatically runs the questions and generates an evaluation report named `new_questions_eval.md`.

The 10 new questions are divided into two categories:

- **4 answerable questions:** questions about indications and contraindications of drugs for which relevant information is available in the corpus.
- **6 unanswerable questions:** questions about information missing from the sources, particularly current drug prices and drugs for which no usable documentation is available.

The script requires the modified version of `answer()` that also returns information about the filter used.

### 1.3. Verification that no oracle filter is used

We verified that the pipeline does not use an oracle filter.

The function:

```python
answer(question: str)
```

receives only the user's question.

Drug detection follows this process:

1. Extract the drug name using `extract_question()`.
2. If no drug is detected, use the catalogue through `noms_dans(question)`.
3. Resolve the corresponding drug IDs and substances.
4. Build the filter using the information actually detected.

The reference annotations and expected answers are not passed to `answer()`.

Therefore, the filter is generated from the question itself, rather than from the expected answer or the reference annotation used during evaluation.

### 1.4. Results – Part A: Previous 15 questions

The evaluation was rerun using only a detected drug filter:

- The drug name is extracted directly from the question.
- No reference `molecule` field is used.
- No expected-section keyword is artificially appended to the question.
- Retrieval is performed using Top-3.

| Method | Result |
|---|---:|
| BM25 + detected filter | **15/15** |
| Hybrid + detected filter | **15/15** |

Both methods successfully retrieved the expected passages for all 15 questions.

The evaluation covers five sections: indications, contraindications, dosage, interactions, and adverse effects, using three drugs: DOLIPRANE, BIOPAMOX, and MIBRAL.

These results measure document retrieval performance, not the medical accuracy of the generated answers.

### 1.5. Results – Part B: 10 new questions 

The 10 questions were executed through the full pipeline.

| Category | Number | Expected behavior |
|---|---:|---|
| Answerable questions | 4 | Generate an answer requiring manual review |
| Information missing from sources (prices) | 3 | Refusal |
| Drugs with missing documentation | 3 | Refusal |
| **Total** | **10** | |

Execution results:

- All 10 drugs were detected from the questions.
- 9 questions used a `Detected` filter.
- 1 question used a `None` filter: cotrimoxazole was identified in the question but was not present in the catalogue.
- All 10 automatic checks passed.

For the three questions about drug prices, the pipeline correctly refused to answer because this information is not covered by the available sources.

For the three questions about drugs without usable documentation, the pipeline also returned refusals.

### 1.6. Review of generated answers

The four answerable questions require manual verification.

| Question | Drug | Generated answer | Verification |
|---|---|---|---|
| 1 | Amlodipine | Therapeutic indications | Manual review required |
| 2 | Azithromycin | Contraindications | Flagged for review |
| 3 | Cefixime | Therapeutic indications | Flagged for review |
| 4 | Ibuprofen | Contraindications | Flagged for review |

The three flagged answers must be examined to verify the relevance of the information and the reliability of the citations.

The remaining six questions produced the expected refusals.

---

## 2. Drug Interactions and Withdrawals

### 2.1. Objective and scope

focuses on enriching the knowledge graph with:

- Drug interactions represented as `INTERAGIT_AVEC` edges.
- Drug withdrawal status based on withdrawal and non-renewal records.

This work depends on the graph skeleton developed in Aya kettab and does not modify files belonging to the other work packages.

### 2.2. Deliverables

Two files were developed:

- `src/pharmeazor/graphe/interactions.py`: handles interaction loading, withdrawal loading, and severity sorting.
- `tests/test_graphe_interactions.py`: contains tests using synthetic data and the actual CSV files from `data/reference/`.

### 2.3. Input data analysis

Two CSV files were analyzed before implementation.

**Interactions: `interactions_40molecules.csv`**

A total of 1,510 rows were measured:

| Interaction level | Number |
|---|---:|
| Precautions for use | 718 |
| Associations not recommended | 639 |
| Contraindications | 153 |
| To be taken into account | 0 |
| **Total** | **1,510** |

Additional measurements:

- 988 Substance targets.
- 522 Class targets.
- `autorite_effective` is Secondary for all rows.
- The source is ANSM, meaning the data is French.
- No row is missing either `url` or `source_origine`.

The 135 INN strings found in the data are raw formulation strings and do not necessarily represent 135 distinct molecules.

**Withdrawals: `retraits_40molecules.csv`**

A total of 1,007 rows were measured:

- 700 rows from the `retraits` sheet.
- 307 rows from the `non_renouveles` sheet.
- 1,001 distinct registration numbers.
- 6 products appear twice.
- The 307 non-renewal rows contain neither a date nor a reason.

### 2.4. Implemented functions

Four public functions were implemented.

| Function | Purpose |
|---|---|
| `niveau_depuis_texte` | Converts textual interaction levels into numerical levels. |
| `peupler_interactions` | Creates `INTERAGIT_AVEC` edges from CSV records. |
| `interactions_du_produit` | Retrieves interactions for a drug's substances and sorts them by severity. |
| `peupler_retraits` | Adds withdrawal status to Drug nodes. |

The interaction levels follow these rules:

- Precautions for use → Level 2.
- Association not recommended → Level 3.
- Contraindication → Level 4.
- Any unknown value raises `ValueError`.

No interaction level is invented or modified.

Each edge contains:

- Severity level.
- Risks.
- Recommended action.
- Original source.
- URL.
- Effective authority.
- Country.

The effective authority is set to `PROFESSIONAL` and the country to `FR`. The original CSV authority value is preserved in `autorite_source_csv`, keeping these two pieces of information separate.

### 2.5. Design decisions

Three main design decisions were made.

**1. Handling missing targets**

When a Substance or ClasseATC node does not already exist in the graph, a new node is created with `origine = "thesaurus"`.

Existing nodes are reused without modifying their attributes.

**2. Substance identity**

The `peupler_interactions` function accepts a `cle_substance` parameter, allowing the normalization rule decided by the team to be integrated later.

By default, the raw INN string is used.

**3. Products appearing multiple times in withdrawal records**

All records are preserved in the node's `retraits` list.

The `retrait_date` and `retrait_motif` attributes are taken from the most recent dated record. The original sheet is also preserved to distinguish withdrawals from non-renewals.

### 2.6. Measured results

The Fiche C completion criteria were verified using the actual CSV files, initially with an empty graph.

| Criterion | Expected | Measured |
|---|---:|---:|
| INTERAGIT_AVEC edges | 1,510 | 1,510 |
| Level 4 interactions | 153 | 153 |
| ClassATC targets | 522 | 522 |
| Edges missing URL or source | 0 | 0 |
| Withdrawal records loaded | 1,007 | 1,007 |

Loading interactions into an empty graph creates:

- 269 Substance nodes.
- 52 ClasseATC nodes.

These numbers should decrease once the catalogue nodes are integrated and the shared substance normalization rule is applied.

A comparison with `drugs_40molecules.csv` also identified 173 substances mentioned in the interactions but absent from the catalogue, without normalization.

### 2.7. Tests

The file `tests/test_graphe_interactions.py` contains 13 tests.

They cover:

- Conversion of the three interaction levels.
- Rejection of unknown values.
- Rejection of records without URLs.
- Sorting interactions from Level 4 to Level 2.
- Reusing existing catalogue nodes.
- Comparing substances against the catalogue.
- Loading interactions from the actual CSV files.
- Loading withdrawal records.

Tests using the actual CSV files are skipped when `data/reference/` is missing. Therefore, a skipped test does not prove that the corresponding data-loading operation succeeded.

