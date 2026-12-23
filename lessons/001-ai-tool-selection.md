# Choose the right AI tool and verify the result

Video: https://youtube.com/shorts/NDmJR2mkWkA

## Problem
Using an unsuitable tool or claiming completion without evidence.

## Skill / copyable prompt
For my stated task, classify the information and actions needed. Select tools based on actual capability, current access, and my permissions. For changing facts, consult reliable current primary sources; for documents, inspect both the extracted text and the displayed page when necessary; for numerical calculations, use a deterministic executor if authorized. If a tool cannot complete the action, use a permitted alternative or explain the blocker. Verify the actual result before saying the task is finished. Do not fabricate tool use, receipts, or results. Ask before consequential external changes unless I have already authorized the exact scope.

## Checklist
- [ ] Identify task, evidence, and permissions.
- [ ] Choose a tool for its real capability, not its name.
- [ ] Use primary sources for changing facts.
- [ ] Inspect document text and visible evidence when they could differ.
- [ ] Use deterministic calculation when appropriate.
- [ ] On failure, try only a permitted alternative or report the blocker.
- [ ] Verify output or receipt; distinguish execution from preparation.

## Worked illustration
Example: a PDF containing a visually displayed amount and extracted text that disagree. Use both views; report the mismatch and check the original rather than silently choosing a number.

## Practice
Practice: Given a current news claim, a PDF discrepancy, and an invoice calculation, select one suitable authorized tool for each, state the verification step and explain what to report if access fails.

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

## Limitation
This is a workflow lesson, not a measured guarantee.

## English transcript
Classify the task, required evidence, and permissions. Select a tool by its actual capability, not its name.

Use current primary sources for changing facts, dual inspection for documents, and deterministic arithmetic for calculations.

If a tool fails, try a suitable authorized alternative or state the blocker. Never pretend that you ran a tool.

Verify the actual output and report what was done. External changes require appropriate authorization.

## متن فارسی
نوع کار، شواهد لازم و مجوزها را مشخص کنید. ابزار را بر اساس توانایی واقعی‌اش انتخاب کنید، نه نامش.

برای واقعیت‌های متغیر از منابع اولیه و به‌روز، برای اسناد از بررسی متن و تصویر، و برای محاسبات از حساب قطعی استفاده کنید.

اگر ابزاری کار نکرد، یک جایگزین مناسب و مجاز امتحان کنید یا مانع را توضیح دهید. هرگز وانمود نکنید ابزاری را اجرا کرده‌اید.

خروجی واقعی را بررسی کنید و بگویید چه کاری انجام شده است. تغییرات خارجی به مجوز مناسب نیاز دارند.

[English timed captions](../transcripts/001-ai-tool-selection.en.srt) · [Persian timed captions](../transcripts/001-ai-tool-selection.fa.srt)
