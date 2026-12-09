# Day 36 AI — Build a Bounded RAG Context With Traceable Citations

**Today’s project:** turn authorized search results into a size-limited evidence package, then check that answer citations reference sources actually included in that package.

Day 35 answered:

> “Which documents may this user retrieve?”

Day 36 answers:

> “Which passages actually reached the model, and which sources may the answer cite?”

**Time:** 1–3 hours.  
**Requirements:** Python standard library only. No API key.  
**Mac and Windows:** identical code.

This is a local context-building exercise—not a live model integration.

## 1. The mental model

```text
Trusted user identity
       ↓
Permission-filtered retrieval — Day 35
       ↓
Select passages within a budget — Day 36
       ↓
Build evidence with source IDs
       ↓
Model generates an answer
       ↓
Check citation IDs against supplied evidence
       ↓
Evaluate whether evidence actually supports the claims
```

The last two steps are different:

- **Citation membership:** was this source supplied?
- **Citation support:** does that source substantiate the claim?

Today we implement membership checking—not factual verification.

## 2. Why a context builder matters

Sending every retrieved document can introduce:

- Unnecessary input.
- Irrelevant passages.
- Unclear source attribution.
- Unexpectedly large requests.

A context builder gives your application an explicit selection policy.

Our practice policy:

1. Preserve retrieval order.
2. Include complete passages that fit.
3. Skip a passage that does not fit and consider later passages.
4. Preserve source IDs.
5. Reject duplicate source IDs.

**Budget unit:** characters in the serialized JSON evidence.

Characters are **not tokens**. This exercise does not calculate a model’s token budget or total request size.

## 3. Prepare your practice folder

Create `day36_context_builder`.

Copy your existing Day 35 `retrieval.py` into it unchanged. Then add:

```text
context_builder.py
demo.py
test_context_builder.py
```

Keep the original Day 35 project intact.

We will treat each `SearchHit` as one evidence passage. In a chunked system, use unique chunk IDs and retain the link to the parent document.

## 4. Implement the evidence package

Put this in `context_builder.py`:

```python
import json
from dataclasses import dataclass

from retrieval import SearchHit


@dataclass(frozen=True)
class EvidenceContext:
    evidence_json: str
    source_ids: tuple[str, ...]


def serialize_sources(sources):
    return json.dumps(
        {"sources": sources},
        ensure_ascii=False,
        separators=(",", ":"),
    )


def build_context(
    hits: list[SearchHit],
    *,
    max_chars: int = 2_000,
) -> EvidenceContext:
    if type(max_chars) is not int or max_chars <= 0:
        raise ValueError("max_chars must be a positive integer")

    if len(serialize_sources([])) > max_chars:
        raise ValueError("Budget cannot fit an empty evidence package")

    seen_ids = set()

    # Validate source identity before selecting passages.
    for hit in hits:
        if (
            not isinstance(hit.document_id, str)
            or not hit.document_id.strip()
        ):
            raise ValueError("Each source needs a non-empty ID")

        if hit.document_id in seen_ids:
            raise ValueError("Duplicate source ID")

        if not isinstance(hit.text, str) or not hit.text.strip():
            raise ValueError("Each passage needs non-empty text")

        seen_ids.add(hit.document_id)

    selected = []

    for hit in hits:
        candidate = {
            "id": hit.document_id,
            "text": hit.text,
        }

        proposed = selected + [candidate]

        if len(serialize_sources(proposed)) <= max_chars:
            selected.append(candidate)

    return EvidenceContext(
        evidence_json=serialize_sources(selected),
        source_ids=tuple(source["id"] for source in selected),
    )


def validate_citations(
    citations: list[str],
    context: EvidenceContext,
) -> None:
    if not isinstance(citations, list) or not all(
        isinstance(item, str) for item in citations
    ):
        raise ValueError("Citations must be a list of strings")

    unknown = set(citations) - set(context.source_ids)

    if unknown:
        raise ValueError(
            "Citations reference sources outside the supplied context"
        )
```

### Understand the important details

**Measure the serialized result**

JSON field names, source IDs, punctuation, and escaped characters consume space too.

We measure the actual evidence string—not just the passage text.

**Preserve retrieval order**

The builder assumes the retriever has already ranked results. It does not invent a second ranking system.

**Skip, rather than truncate**

If a passage does not fit, our policy skips it.

Blindly truncating text could remove a qualifier such as:

> “This allowance applies only to approved business travel.”

Skipping is not universally optimal either. It may omit the best evidence. That is a policy to evaluate, not a guarantee of answer quality.

**Reject duplicate IDs**

If two different passages share one ID, a citation becomes ambiguous.

## 5. Demonstrate budget selection

Put this in `demo.py`:

```python
import json

from context_builder import build_context, validate_citations
from retrieval import SearchHit


def main():
    # Synthetic stand-ins for already-authorized retrieval results.
    hits = [
        SearchHit(
            document_id="P1",
            text="Meal allowance: INR 500 per day.",
            score=3,
        ),
        SearchHit(
            document_id="P2",
            text="Long background passage. " * 100,
            score=2,
        ),
        SearchHit(
            document_id="P3",
            text="Claims require a receipt.",
            score=1,
        ),
    ]

    context = build_context(hits, max_chars=220)

    print("Included sources:", context.source_ids)
    print("Evidence characters:", len(context.evidence_json))

    print(
        json.dumps(
            json.loads(context.evidence_json),
            indent=2,
            ensure_ascii=False,
        )
    )

    assert context.source_ids == ("P1", "P3")
    assert len(context.evidence_json) <= 220

    validate_citations(["P1"], context)
    print("P1 citation membership: accepted")

    try:
        validate_citations(["P2"], context)
    except ValueError:
        print("P2 citation membership: rejected")


if __name__ == "__main__":
    main()
```

Run with your virtual environment activated:

```bash
python demo.py
```

On Mac, outside the environment, use `python3` if needed.

Expected key results:

```text
Included sources: ('P1', 'P3')
P1 citation membership: accepted
P2 citation membership: rejected
```

**P2 was retrieved but not supplied in the final context.** Therefore, the answer cannot legitimately attribute its evidence to P2 in this workflow.

The pretty-printed JSON is for display only. Its character count differs from the compact string we budgeted.

## 6. Test the boundaries

Put this in `test_context_builder.py`:

```python
import unittest

from context_builder import build_context, validate_citations
from retrieval import SearchHit


class ContextBuilderTests(unittest.TestCase):
    def test_context_stays_within_budget(self):
        hits = [
            SearchHit("P1", "Short policy.", 2),
            SearchHit("P2", "Long passage. " * 100, 1),
        ]

        context = build_context(hits, max_chars=120)

        self.assertLessEqual(len(context.evidence_json), 120)
        self.assertEqual(context.source_ids, ("P1",))

    def test_later_small_passage_can_fit(self):
        hits = [
            SearchHit("P1", "x" * 1_000, 3),
            SearchHit("P2", "Short policy.", 2),
        ]

        context = build_context(hits, max_chars=120)

        self.assertEqual(context.source_ids, ("P2",))

    def test_duplicate_ids_are_rejected(self):
        hits = [
            SearchHit("P1", "First passage.", 2),
            SearchHit("P1", "Different passage.", 1),
        ]

        with self.assertRaises(ValueError):
            build_context(hits)

    def test_unknown_citation_is_rejected(self):
        context = build_context([
            SearchHit("P1", "A policy passage.", 1),
        ])

        with self.assertRaises(ValueError):
            validate_citations(["P99"], context)


if __name__ == "__main__":
    unittest.main()
```

Run:

```bash
python -m unittest -v
```

**Expected:** four passing tests.

## 7. Handle empty context honestly

These situations can all produce an empty evidence package:

- No documents matched.
- Matching documents were unauthorized.
- Authorized passages existed, but none fitted the budget.

An empty package does **not** prove no policy exists.

A suitable application response might be:

> “I don’t have sufficient accessible evidence to answer this question.”

Do not fabricate an allowance or reveal the existence of restricted documents.

Also note: `validate_citations([], context)` passes because no unknown IDs were cited. It does **not** establish that an answer contains sufficient citations. Citation requirements belong in a separate answer policy.

## 8. Security and correctness limits

### Context building does not authorize documents

Our builder trusts the supplied `SearchHit` objects.

The real application must obtain them through permission-aware retrieval. Passing arbitrary hits directly bypasses Day 35’s boundary.

### JSON formatting is not a security sandbox

Encoding passages as JSON preserves structure and escaping. It does not make document content authoritative instructions or eliminate prompt-injection risk.

### Membership is not support

This answer could pass membership checking:

```text
“Employees receive INR 50,000 per meal. [P1]”
```

Yet P1 says INR 500 per day.

You still need factual evaluation or review.

## 9. Your assignment

Add six tests:

1. Empty hits produce an empty source list.
2. A budget too small for the empty package is rejected.
3. An authorized, included source ID is accepted as a citation.
4. A citation supplied as a string instead of a list is rejected.
5. The exact serialized size fits; one character less excludes that passage.
6. Passage text containing quotes and newlines survives JSON serialization unchanged.

For the last test, compare the decoded text:

```python
decoded = json.loads(context.evidence_json)

self.assertEqual(
    decoded["sources"][0]["text"],
    original_text,
)
```

**Expected total:** ten tests.

### EOD mini-project

Connect the components:

```python
hits = search_documents(principal, query, documents)
context = build_context(hits, max_chars=300)
```

Demonstrate:

- An unauthorized document never enters the evidence package.
- An oversized passage is skipped.
- Included source IDs are accepted.
- Excluded source IDs are rejected.
- Empty evidence leads to an insufficient-evidence outcome.

Use synthetic documents and assertions. No model call is necessary today.

## 10. Corporate and client troubleshooting

A client reports:

> “The answer cites a policy, but that passage was not sent to the model.”

Investigate:

1. What exact evidence package was assembled?
2. Did budget selection exclude the cited passage?
3. Were source IDs unique and stable?
4. Was the answer reused from a different context?
5. Did citation validation run before publishing?

Keep diagnostic records access-controlled. Do not log every sensitive passage indiscriminately.

## EOD checklist

- [ ] Evidence stays within the declared character budget.
- [ ] Complete passages retain their source IDs.
- [ ] Duplicate IDs are rejected.
- [ ] Citations reference only included sources.
- [ ] Empty context is handled without guessing.
- [ ] Ten tests pass.

**Remember: retrieved is not necessarily included; included is not necessarily sufficient; cited is not necessarily supported.**
