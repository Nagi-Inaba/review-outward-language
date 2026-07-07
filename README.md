# review-outward-language

`review-outward-language` is a Codex skill for reviewing whether a shareable output still contains inward-facing, draft-like, author-centric, or private working-context phrasing.

It is designed for outputs that need to be shown to people outside the immediate working context, such as clients, stakeholders, reviewers, public readers, or other collaborators who should not need hidden project context to understand the material.

## What It Does

The skill helps Codex review wording by audience fit and document stance, not only by keyword matching.

It is useful for checking:

- language that reads like an internal memo rather than a finished explanation
- author-centric wording that focuses on how the work was created instead of what the reader receives
- temporary or draft-like headings, filenames, and attachment descriptions
- hidden context such as chats, local paths, generated URLs, logs, or prior corrections
- process-heavy explanations that distract from the actual deliverable
- wording that assumes the reader already knows the work history

The goal is not to make every document formal. The goal is to make the output intelligible, appropriate, and complete for its intended reader.

## Install

Copy the skill folder into your Codex skills directory:

```powershell
Copy-Item -Recurse .\skill\review-outward-language "$env:USERPROFILE\.codex\skills\review-outward-language"
```

On macOS or Linux:

```bash
cp -R ./skill/review-outward-language ~/.codex/skills/review-outward-language
```

Restart Codex or refresh the skill list if needed.

## Usage

Invoke the skill when reviewing any output that may be shared externally:

```text
Use $review-outward-language to review this draft for inward-facing phrasing and suggest outward-facing revisions.
```

You can use it with plain text, email drafts, report sections, slide text, attachment lists, filenames, README files, proposals, or other shareable materials.

## Example

Input:

```text
This is the current explanation direction we checked here. For now, send the ZIP we made and mention that the later text can be inserted in PowerPoint.
```

Possible review:

| Severity | Inward-facing signal | Suggested outward-facing wording |
| --- | --- | --- |
| Revise | "current explanation direction" reads like a working note | "Recommended explanation" |
| Revise | "checked here" exposes work-session context | Remove unless the review itself matters to the reader |
| Polish | "later text can be inserted" sounds operational and rough | "Text for placement in PowerPoint can be generated separately" |

Possible rewrite:

```text
The recommended explanation is to send the ZIP package and note that PowerPoint placement text can be generated separately for titles, labels, annotations, and source notes.
```

## Repository Layout

```text
skill/
  review-outward-language/
    SKILL.md
    agents/
      openai.yaml
examples/
  inward-facing-sample.md
  review-output-sample.md
```

The actual Codex skill is the `skill/review-outward-language/` folder. The repository README and examples are for public documentation only.

## License

No license has been selected yet.

Before encouraging third-party reuse, add an explicit license such as MIT, Apache-2.0, or another license appropriate for your intended use.
