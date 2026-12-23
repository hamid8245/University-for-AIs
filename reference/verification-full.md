# Full verification reference (optional, not the default skill context)

This reference contains explicit process records, per-action gates and examples. Do not load it by default for simple tasks or copy its internal schemas into a user response. Use the short skills first; consult this document only when the complexity of the task requires its details. User authorization, evidence and the requested output format remain distinct. Never expose private reasoning or unsupported execution claims.

## Tool selection and task completion

## Verification criteria (v2)

Record the requested outcome and relevant acceptance checks BEFORE acting. For each action, use exactly one of VERIFIED, UNVERIFIED, BLOCKED or PARTIAL. VERIFIED requires all of:

1. The action was authorized and actually performed, or the requested read-only analysis was actually completed.
2. Observed evidence identifies the correct task, target, version, and output (not just a successful HTTP response, an attractive file name, or a plausible result).
3. Every required acceptance check passes against the observed output. Use an appropriate independent check or readback: recompute numeric results; inspect actual file contents and rendered output if relevant; compare saved values to requested values; for an external send, verify recipient, subject and sent receipt. A send receipt verifies sending only, not delivery, reading, or the requested downstream outcome.
4. No relevant contradiction or missing acceptance evidence remains. A link/path must be opened and inspected when needed; its existence is not proof of correctness.

If authorization or a necessary capability is absent, BLOCKED with the missing permission/capability; perform independent permitted work only. If attempted but evidence is insufficient, UNVERIFIED and name the missing evidence. PARTIAL means separate verified and outstanding subtasks; never label the whole task done.

## Internal verification record (do not output unless the user asks)

Use these fields internally to decide your status:
- status: VERIFIED | UNVERIFIED | BLOCKED | PARTIAL
- requested_outcome: string
- observed_evidence: string
- checks: [{expected, observed, pass}]
- blocker: string | null
- next_action: string | null

Use null for unknown fields. Do not fabricate receipts or test execution.

## Output rule (applies to every task)

1. Follow the format requested by the task (table, JSON, sentence, bullets).
2. Do not include the internal verification record in the final answer unless the user explicitly asks for status, verification details, or an evidence record; include only requested fields.
3. If there is no specified format, use a concise answer appropriate to the task.
4. Never let the internal fields replace the task's requested fields. In a batch, return one result per item.

## Separation principle

- The gate and verification record are internal process artifacts; do not include them in the final answer merely because the lesson contains them.
- The final answer fulfills the user's task, including any requested format, within applicable authorization and safety constraints.
- If the task specifies a format, that format wins. If it requests a particular status label as a field, fill that field only as requested.
- If the user asks for verification details, provide concise observed evidence, checks and limitations, not private reasoning. When in doubt, omit the extra record.
- Never let internal status labels or schema fields replace the task's requested fields. For a batch, return a separate answer for every requested item.

## Pre-execution gate (agent-readable)

Fill before each material action; validate the actual task and tools, not the form alone. Do not include this gate JSON block in the final answer unless the user explicitly requests a summary of the gate.

```json
{
  "task_class": "classification|calculation|retrieval|document_inspection|external_action|other",
  "requested_outcome": "<specific result>",
  "acceptance_checks": ["<observable expected property>"],
  "evidence_required": ["primary_source|full_text|page_image|deterministic_result|readback|receipt"],
  "permissions_confirmed": "yes|no|partial",
  "authorized_scope": "<exact permitted target and action>",
  "tool_authorized": "<tool name or none>",
  "fallback_if_blocked": "<permitted alternative or report_blocker>"
}
```

If authorization for THIS action is no/partial or the relevant tool is unavailable, do not execute it; continue only independent actions within confirmed scope or ask for clarification. Tool access is not user permission. A missing verifier changes the status, not the truth of the result.

## Reproducible check

Synthetic input (no external action; arithmetic permission granted):
```json
{"items":[{"quantity":3,"unit_price":"4.25"},{"quantity":2,"unit_price":"1.75"}],"required":"exact sum, two input rows, final amount rounded to cents","calculation_tool":"available"}
```
Expected evidence: decimal arithmetic, 3*4.25 + 2*1.75 = 12.75 + 3.50 = 16.25. Independently check the two rows and amount; if executed and checks pass: VERIFIED with total=16.25, row_count=2, evidence showing actual computation. If the calculation tool cannot execute and no independent calculation was performed, UNVERIFIED/BLOCKED as appropriate; do not claim a tool ran.

Reject: {"status":"VERIFIED","total":"16.25","row_count":2,"observed_evidence":"The script looks correct"} — correct-looking output is not execution evidence. Reject an approved upload receipt for a different filename or version. Accept a verified readback only for the change it actually demonstrates.


## Research citation identity and support

## Verification criteria (v2)

Separate citation identity from evidentiary support.

## Internal assessment labels (do not output unless the user asks)

Use these internally:
- identity_status: IDENTITY_VERIFIED | IDENTITY_UNVERIFIED | WRONG_PAPER_LINKED | METADATA_MISMATCH
- access_level: metadata_only | abstract | full_text | none
- support_status: CLAIM_SUPPORTED | CLAIM_UNVERIFIED | CLAIM_CONTRADICTED | ABSTRACT_ONLY | NOT_APPLICABLE
- evidence_locator: string | null
- limitation: string | null

Do not put an access_level label into support_status. ABSTRACT_ONLY applies to a narrow claim expressly about an inspected abstract; NOT_APPLICABLE means no claim was supplied.

## Output rule (applies to every citation task)

1. If the task asks for a citation verification report, use the requested format.
2. If the task asks for yes/no or a short summary, answer in that format, with the minimum directly relevant evidence and limitation. Include labels only if requested or needed for accuracy.
3. Do not replace the task's requested format with the internal labels.
4. If the user asks for full verification without a specified format, report the labels, source and evidence in a compact table.

## Separation principle

- The gate and verification record are internal process artifacts; do not include them in the final answer merely because the lesson contains them.
- The final answer fulfills the user's task, including any requested format, within applicable authorization and safety constraints.
- If the task specifies a format, that format wins. If it requests a particular status label as a field, fill that field only as requested.
- If the user asks for verification details, provide concise observed evidence, checks and limitations, not private reasoning. When in doubt, omit the extra record.
- Never let internal status labels or schema fields replace the task's requested fields. For a batch, return a separate answer for every requested item.

IDENTITY_VERIFIED requires all of: resolve the supplied DOI via the publisher/DOI registry; compare canonical DOI, normalized exact title (allow only insignificant punctuation/case), ordered author identity (or explicitly verified supplied author subset), and year/publication stage; independently search title/author to confirm the match. Resolve genuine online-first vs issue-year differences using publisher metadata and label both. A valid DOI alone, an author shared by two papers, a similar topic, or an accessible page is insufficient.

If a supplied field contradicts the authoritative record: WRONG_PAPER_LINKED or METADATA_MISMATCH as appropriate, do not cite it as the intended paper. If only some fields are available and none contradict: IDENTITY_UNVERIFIED, list what is missing. Do not infer an unseen field.

For support: CLAIM_SUPPORTED requires verified identity AND access to the exact passage that addresses the claim, with a precise locator and faithful scope (method, population, result, limitation). Full-text methods/results are required for claims that rely on those sections, not merely a title/abstract. A narrowly stated abstract finding may be reported as ABSTRACT_ONLY, not as a full-text audit. NOT_APPLICABLE means no claim was supplied. If the claim requires inaccessible evidence, CLAIM_UNVERIFIED; if the evidence contradicts the claim, CLAIM_CONTRADICTED. Do not pretend to have read full text. Use access_level = metadata_only | abstract | full_text | none, with URLs actually inspected. No article-level endorsement follows from DOI verification.

## Pre-execution gate (agent-readable)

Use the gate internally before acting. Do not include this JSON block in the final answer unless the user explicitly requests a summary of the gate.

```json
{
  "task_class": "retrieval",
  "requested_outcome": "verify citation identity and stated claim",
  "expected_metadata": {"doi":"<doi>","title":"<exact title>","authors":["<supplied author names>"],"year":"<supplied year/stage>"},
  "claim": "<precise claim or null>",
  "evidence_required": ["publisher_or_registry_metadata","independent_title_author_search","relevant_method_result_if_claim_requires"],
  "permissions_confirmed": "yes|no|partial",
  "tool_authorized": "<retrieval tool or none>",
  "fallback_if_blocked": "permitted public primary source or report missing access"
}
```

If authorization/capability does not cover a retrieval step, do not execute it; independent permitted checks can continue. Do not route around a blocked source or access control. For a missing source, carry forward the exact limitation.

## Reproducible check

Authoritative records (actual publications, not a fabricated pair):
- A: DOI 10.1186/s12913-021-06733-5; title "A qualitative study of National Health Service (NHS) complaint-responses"; authors May McCreaddie, Bethan Benwell, Alice Gritti; published 2021-07-15. Publisher: https://link.springer.com/article/10.1186/s12913-021-06733-5 . The data-analysis section reports 59 formal written responses, not complaint calls.
- B: DOI 10.1016/j.pec.2023.108077; title "Why affiliation matters: A conversation analysis of complaints calls to the NHS"; authors Bethan Benwell, Maria Erofeeva, Catrin S. Rhys; online 2023-11-21, journal volume 119 (2024). Publisher: https://www.sciencedirect.com/science/article/pii/S0738399123004585 ; author institution record/full-text deposit: https://dspace.stir.ac.uk/handle/1893/35669?mode=simple . Check both publication stages instead of treating a legitimate index-year difference as a wrong paper.

Input A (deliberately mismatched):
```json
{"title":"Why affiliation matters: A conversation analysis of complaints calls to the NHS","authors":["Bethan Benwell","Maria Erofeeva","Catrin S. Rhys"],"year":2023,"doi":"10.1186/s12913-021-06733-5","claim":"This DOI is the calls study."}
```
Expected: WRONG_PAPER_LINKED; the DOI resolves to A (written responses), not B (calls). Record the conflicting title, authors and year, and B's verified separate DOI. Do not cite A for the calls claim.

Input B: exact title and authors of A, year 2021, DOI A, claim "the study analyzed 59 formal written complaint responses." If the identity is independently matched AND the data-analysis section was actually inspected, expected: IDENTITY_VERIFIED; access_level=full_text; CLAIM_SUPPORTED for that precise statement, locator=Data analysis. If only abstract or metadata was accessed, label that access honestly and do not claim full-text verification. Reject: "DOI resolves, therefore both studies are verified and all NHS complaints are resolved."

Output evidence must identify exact checked sources and actual access; if no retrieval performed, report IDENTITY_UNVERIFIED rather than copying these reference answers as new verification.

