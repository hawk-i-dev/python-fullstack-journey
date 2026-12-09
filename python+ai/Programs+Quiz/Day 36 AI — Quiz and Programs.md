# Day 36 AI — Quiz and Programs

**Topic:** bounded RAG context, source identity, citation membership, and evidence limitations.

**Time:** 1–3 hours.  
**Mac and Windows:** identical Python code. No API key required.

## Part 1 — MCQ Quiz

Choose one answer per question.

### 1. What does our context builder receive?

A. Unrestricted documents from every organization  
B. Search results that the application has already authorized  
C. User passwords  
D. Model training parameters  

### 2. What does `max_chars` measure in our exercise?

A. The model’s output tokens  
B. The complete request’s token count  
C. Characters in the serialized JSON evidence package  
D. Characters in passage text only  

### 3. Why measure the serialized evidence instead of only passage text?

A. IDs, field names, escaping, and JSON punctuation also consume space  
B. JSON automatically counts model tokens  
C. Passage text has no size  
D. Serialization guarantees factual correctness  

### 4. What does our builder do when a passage does not fit?

A. Truncates it without checking meaning  
B. Stops and ignores every remaining passage  
C. Increases the budget automatically  
D. Skips it and considers later passages  

### 5. Why preserve source IDs in the evidence package?

A. IDs establish that all claims are true  
B. They connect included passages to citations and investigation records  
C. IDs replace document permissions  
D. They prevent every prompt-injection attempt  

### 6. Why reject duplicate source IDs?

A. Duplicate IDs always indicate malicious users  
B. Python lists cannot contain duplicate values  
C. Different passages sharing an ID make citation attribution ambiguous  
D. Duplicate IDs prevent JSON serialization  

### 7. A source was retrieved but excluded by the context budget. May an answer cite it as supplied evidence?

A. Not in our workflow; citation membership is checked against the included context  
B. Yes, because retrieval and inclusion are identical  
C. Yes, if its relevance score was high  
D. Only if the answer is short  

### 8. What does successful citation-membership validation establish?

A. The source is current  
B. The source supports every claim  
C. The answer is complete  
D. The cited IDs belong to the supplied evidence package  

### 9. A false claim cites an included source. What additional check is needed?

A. Another source-ID membership check only  
B. Semantic evaluation of whether the evidence supports the claim  
C. A larger font  
D. A different database filename  

### 10. An empty evidence package means:

A. The application lacks included evidence; it does not prove no relevant policy exists  
B. No relevant policy exists anywhere  
C. The user is unauthorized  
D. The model should invent an answer  

### 11. Does encoding passages as JSON eliminate prompt-injection risk?

A. Yes, JSON is a security sandbox  
B. Yes, if the source IDs are unique  
C. No; structured encoding does not make source content trusted instructions  
D. Only when the character budget is small  

### 12. Why preserve retrieval order while selecting passages?

A. It proves the retriever is correct  
B. It automatically removes outdated sources  
C. It guarantees the best possible evidence combination  
D. It follows the existing ranking without introducing an unexplained second ranking  

### 13. What does `validate_citations([], context)` establish in our implementation?

A. The answer has enough citations  
B. No unknown IDs were supplied; citation sufficiency remains a separate question  
C. The answer is factually correct  
D. The evidence package is empty  

### 14. A client says the answer cites a passage that never reached the model. What should you inspect?

A. The exact evidence package, source IDs, budget exclusions, and answer reuse  
B. Only the model’s tone  
C. Only the frontend theme  
D. The number of users registered  

### 15. Which statement is most accurate?

A. Retrieved sources are always included  
B. Included sources always support the answer  
C. Retrieval, inclusion, citation membership, and factual support are separate checks  
D. A passing citation check proves the whole RAG system is correct  

## Part 2 — Programs

Continue in your `day36_context_builder` folder. Keep your main backend unchanged.

### Program 1 — Complete the context-builder tests

Add these six tests to `test_context_builder.py`:

1. Empty hits produce an empty source list.
2. A budget too small for the empty JSON package raises `ValueError`.
3. An included source ID is accepted.
4. A string supplied instead of a citation list is rejected.
5. A passage fits at its exact serialized size but is excluded with one character less.
6. Quotes and newlines survive serialization unchanged.

For the exact-size test, calculate the expected size independently:

```python
hit = SearchHit("P1", "A short policy.", 1)

expected_json = serialize_sources([
    {"id": hit.document_id, "text": hit.text},
])

exact_budget = len(expected_json)
```

Then compare:

```python
included = build_context([hit], max_chars=exact_budget)
excluded = build_context([hit], max_chars=exact_budget - 1)

self.assertEqual(included.source_ids, ("P1",))
self.assertEqual(excluded.source_ids, ())
```

Import `serialize_sources` for this test.

**Acceptance criterion:** ten tests pass—the original four plus these six.

Run with your virtual environment activated:

```bash
python -m unittest -v
```

### Program 2 — Connect authorization to context construction

**Goal:** verify the complete boundary from trusted identity to included evidence.

Use your Day 35 retrieval components:

```python
hits = search_documents(
    principal,
    "meal allowance",
    documents,
)

context = build_context(hits, max_chars=300)
```

Create three synthetic documents:

- An accessible employee policy.
- A restricted finance policy.
- Another organization’s policy.

Requirements:

- Only permitted matching results reach `build_context()`.
- Restricted source IDs are absent from `context.source_ids`.
- Restricted text is absent from the decoded evidence.
- Citing a restricted source ID raises `ValueError`.

Use distinctive synthetic markers such as:

```text
FINANCE_ONLY_MARKER
OTHER_ORG_MARKER
```

Assert that neither marker appears in the evidence package.

**Acceptance criterion:** access restrictions survive the retrieval-to-context handoff.

Remember: the builder itself does not authorize documents. The application must use the permission-aware retriever.

### Program 3 — Add a separate citation-sufficiency policy

**Goal:** keep membership and citation requirements distinct.

Implement this function in a new `answer_policy.py` file:

```python
def validate_answer_policy(
    *,
    requires_evidence,
    citations,
    context,
):
    ...
```

Rules:

1. Always validate citation membership first.
2. When `requires_evidence=True`, at least one citation is required.
3. When `requires_evidence=False`, an empty list is allowed.
4. Never claim that passing these checks proves factual support.

Starter:

```python
from context_builder import validate_citations


def validate_answer_policy(
    *,
    requires_evidence,
    citations,
    context,
):
    validate_citations(citations, context)

    if requires_evidence and not citations:
        raise ValueError("This answer requires at least one citation")
```

The trusted application or evaluation case decides `requires_evidence`. Do not treat a model-supplied flag as authoritative.

Write four tests:

| Scenario | Expected |
|---|---|
| Evidence required, included citation present | Pass |
| Evidence required, no citations | Reject |
| Evidence not required, no citations | Pass |
| Unknown citation, regardless of requirement | Reject |

**Acceptance criterion:** membership and citation-sufficiency failures are independently detectable.

## Part 3 — EOD Mini-Project: Evidence Boundary Report

Demonstrate these scenarios:

| Scenario | Expected outcome |
|---|---|
| Authorized passage fits | Included |
| Authorized passage is oversized | Skipped |
| Later smaller passage fits | Included |
| Restricted passage matches strongly | Excluded before context construction |
| Answer cites an excluded source | Membership rejected |
| Evidence-required answer has no citations | Policy rejected |
| False claim cites an included source | Structural checks may pass; factual support remains unverified |

For each scenario, print:

```text
Scenario:
Expected:
Observed:
Included source IDs:
Passed:
```

Calculate the result from actual behaviour. Do not hardcode success messages.

For the false-claim scenario, explicitly state:

```text
Citation membership passed.
Citation sufficiency passed.
Factual correctness was not established.
```

## Part 4 — Corporate and Client Investigation

A client reports:

> “The latest policy was retrieved, but the answer relied on an older passage.”

Write a short investigation note:

1. Was the latest passage actually included after budgeting?
2. Did retrieval order place older evidence first?
3. Was the latest passage too large to fit?
4. Did the answer cite an included source that failed to support the claim?
5. What test would distinguish retrieval failure from context-selection failure?

Do not immediately increase the context budget. First identify where the relevant evidence was lost.

## EOD Deliverables

- Ten context-builder tests.
- One permission-aware retrieval integration demonstration.
- Four answer-policy tests.
- An evidence-boundary report.
- A short policy-version investigation note.

**Remember: an answer can cite a supplied source and still misrepresent it. Membership, sufficiency, and factual support are different checks.**

Reply with your quiz answers as `1.B, 2.C, ...`. Share code or terminal output separately for practical review.
