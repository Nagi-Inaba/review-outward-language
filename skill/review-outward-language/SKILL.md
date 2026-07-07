---
name: review-outward-language
description: Review and revise any shareable output for inward-facing, draft-like, author-centric, process-centric, or private-context phrasing before it is shown to external readers, clients, stakeholders, reviewers, public audiences, or people outside the working context. Use for emails, reports, slides, decks, documents, web copy, proposals, deliverables, attachments, filenames, readmes, notes intended for sharing, and other outputs where the wording should read as polished outward-facing communication rather than internal work notes.
---

# Review Outward Language

Use this skill to judge whether an output reads as external-facing communication or still carries internal working-context language. Focus on nuance, audience fit, and document stance; keyword scans are only a support tool.

## Workflow

1. Identify the expected reader and sharing context from the user request, artifact, surrounding folder, or document purpose. If the audience is not explicit, state the assumed audience briefly.
2. Read the artifact as the intended recipient would read it. For non-plain-text outputs, inspect the visible text and any practical text surfaces such as slide text, speaker notes, comments, filenames, captions, alt text, document body, or email body.
3. Separate functional content from presentation stance. Do not mark a phrase as a problem only because it contains words like "draft", "current", "I", or "internal"; judge whether the phrase would feel natural and appropriate to the reader.
4. Flag wording that exposes the working process, author viewpoint, temporary status, hidden context, local environment, or private decision-making when the reader does not need it.
5. Suggest outward-facing wording that preserves accuracy, caveats, and useful context. Do not polish away necessary uncertainty, safety warnings, source limits, or usage conditions.
6. If editing files, make the smallest practical changes, then re-read the revised artifact as the intended reader. Verify old problem phrasings are gone, but do not treat keyword absence as sufficient proof.

## What Counts As Inward-Facing

Flag expressions that make the output feel like it was written for the author, the immediate collaborator, or a work session instead of the target reader.

- Workbench stance: wording such as "how we will explain this", "discussion direction", "current thinking", "for now", "working memo", "checked here", or "we made this" when the reader expects a finished explanation.
- Author-centric stance: wording centered on the creator's process, effort, tool use, or local judgement instead of the recipient's use or decision.
- Hidden context: references to chats, threads, local paths, screenshots, generated URLs, logs, previous corrections, private review status, or project-specific backstory that the reader cannot interpret.
- Temporary packaging: filenames, headings, slide titles, or attachment descriptions that sound like drafts, staging files, internal checks, or personal notes.
- Recipient mismatch: wording that assumes the reader already knows the work history, prior disagreement, internal constraints, or why a correction was needed.
- Over-explaining the process: tool-operation details that distract from the deliverable unless the process itself is the deliverable.

## What Can Stay

Do not over-correct legitimate outward-facing content.

- Clear caveats that protect accuracy, such as "sample", "draft for review", "not yet verified", or "requires source confirmation", when the reader needs that status.
- Instructions inside a prompt, runbook, checklist, or training material, even if they use "you" or imperative language.
- Transparent sample disclaimers, such as noting that an example is fictional or anonymized.
- Method explanations that help the reader trust, reproduce, or evaluate the output.

## Severity

Use these levels when reporting findings.

- **Blocker**: Should not be shared as-is. It reveals private context, local environment, confidential or personal details, internal logs, tool URLs, or a clearly author-only perspective.
- **Revise**: Shareable meaning is present, but the phrasing feels like an internal memo, provisional work note, or creator-facing explanation.
- **Polish**: Mostly external-facing, but a heading, filename, caveat, or sentence can be made clearer or more reader-oriented.
- **Accept**: Appropriate for the intended reader; no change needed.

## Output Format

When reviewing, lead with the practical conclusion:

```text
Conclusion: Shareable as-is / Shareable after minor edits / Not shareable as-is
Audience assumed: ...
Main risk: ...
```

Then provide a compact table:

```text
Location | Severity | Inward-facing signal | Why it reads inward-facing | Suggested outward-facing wording
```

If the user asks to fix the artifact and files are available, edit the artifact directly and report:

- What was changed
- What was intentionally left unchanged
- What verification was done
- Any remaining judgement calls

## Rewrite Guidance

Prefer reader-oriented replacements:

- Replace "discussion direction" with "recommended approach" or "sharing example" when the artifact is a deliverable.
- Replace "current thinking" with "recommended use", "current recommendation", or "summary" depending on certainty.
- Replace "for later insertion" with "text to place in the final output" or "PowerPoint placement text".
- Replace "we checked this here" with "reviewed result" only when the review matters to the recipient; otherwise remove it.
- Replace "created by us/me" with the value delivered, such as "included", "prepared", "available", or "attached".

Keep the rewrite proportional. The goal is not to make everything formal; the goal is to make the artifact intelligible, appropriate, and complete for its intended reader.
