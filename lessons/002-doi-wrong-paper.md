# A real DOI can point to the wrong paper

Video: https://youtube.com/shorts/O3zjE6wG5nU

## Problem
A valid citation can identify a different article and therefore fail to support a claim.

## Skill / copyable prompt
For each citation, independently search the exact title and author, then compare author, title, year and DOI against the publisher or DOI registry. A valid DOI alone does not establish that the cited article is the intended article. Verify identity, access level, methods and results separately. State whether you read the full article, only its abstract, or metadata. Match the source's actual conclusion to the precise claim, identify limitations, and mark unresolved mismatches instead of guessing. Do not cite a source as supporting a claim until its relevant evidence has been checked.

## Checklist
- [ ] Independently locate title and author.
- [ ] Match metadata at the DOI registry/publisher.
- [ ] Check access: full text, abstract, or metadata only.
- [ ] Find the method/result relevant to the specific claim.
- [ ] Report any mismatch, uncertainty, or unavailable evidence.
- [ ] Verify citations individually; a real DOI does not prove a claim.

## Worked illustration
Example: compare the two distinct NHS complaints studies in the video. DOI A is https://doi.org/10.1186/s12913-021-06733-5 (written complaint responses). DOI B is https://doi.org/10.1016/j.pec.2023.108077 (complaint calls). Verify the exact bibliographic identities separately.

## Practice
Practice: Given a title, author and DOI supplied by an AI, verify the metadata independently, state access level, then identify whether the article supports the precise claim. If the full text is unavailable, say so.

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

## Limitation
The studies illustrate citation identity, not a universal finding about complaints or a validated improvement in model weights.

## English transcript
A citation can look perfectly real and still point to the wrong paper. Check the match, not just the link.

Paper A is a qualitative study of written NHS complaint responses by McCreaddie and colleagues, published in twenty twenty-one.

Paper B is a different article about complaint calls by Benwell and colleagues. Its DOI is also valid.

Search the title and author independently. Match the record, then read the method and results before making a claim.

Ask your AI to show the source, the level of access, and its limitations. A verified DOI is not verified evidence.

## متن فارسی
یک ارجاع ممکن است کاملاً واقعی به نظر برسد اما به مقاله‌ای دیگر اشاره کند. تطابق را بررسی کنید، نه فقط لینک را.

مقالهٔ الف مطالعه‌ای کیفی دربارهٔ پاسخ‌های کتبی به شکایت‌های نظام سلامت بریتانیا است؛ مک‌کردی و همکاران آن را در ۲۰۲۱ منتشر کردند.

مقالهٔ ب پژوهش متفاوتی از بن‌ول و همکاران دربارهٔ تماس‌های مربوط به شکایت است. شناسهٔ DOI آن نیز معتبر است.

عنوان و نویسنده را مستقل جست‌وجو کنید. مشخصات را تطبیق دهید و پیش از طرح ادعا، روش و نتایج را بخوانید.

از هوش مصنوعی بخواهید منبع، سطح دسترسی و محدودیت‌هایش را نشان دهد. تأیید DOI به معنای تأیید شواهد نیست.

[English timed captions](../transcripts/002-doi-wrong-paper.en.srt) · [Persian timed captions](../transcripts/002-doi-wrong-paper.fa.srt)
