# review-outward-language

## 日本語

`review-outward-language` は、外部に共有するアウトプットが、内向きの作業メモのような表現になっていないかを確認するための Codex スキルです。

単なるキーワード検査ではなく、読み手、共有文脈、文書の立ち位置を踏まえて、文章が外向けの説明として自然に読めるかを確認します。

### できること

このスキルは、以下のような表現を見直すために使います。

- 完成した説明ではなく、内部メモのように読める表現
- 成果物よりも作成者の作業過程に寄った表現
- 一時的な見出し、ファイル名、添付説明
- チャット、ローカルパス、生成URL、ログ、過去の修正経緯など、読み手に不要な背景情報
- 成果物よりもツール操作や作業手順が前面に出すぎている説明
- 読み手が作業履歴を知っている前提になっている文章

目的は、文章をすべて硬い表現にすることではありません。読み手にとって自然で、必要な情報が過不足なく伝わる外向けの表現に整えることです。

### インストール

このリポジトリのスキルフォルダを、Codex のスキルディレクトリへコピーします。

Windows PowerShell:

```powershell
Copy-Item -Recurse .\skill\review-outward-language "$env:USERPROFILE\.codex\skills\review-outward-language"
```

macOS / Linux:

```bash
cp -R ./skill/review-outward-language ~/.codex/skills/review-outward-language
```

必要に応じて Codex を再起動するか、スキル一覧を更新してください。

### 使い方

外部共有前の文章や資料を確認したいときに、次のように依頼します。

```text
Use $review-outward-language to review this draft for inward-facing phrasing and suggest outward-facing revisions.
```

文章、メール、報告書、スライド文面、添付ファイル一覧、ファイル名、README、提案書など、媒体を限定せずに使えます。

### 例

入力例:

```text
This is the current explanation direction we checked here. For now, send the ZIP we made and mention that the later text can be inserted in PowerPoint.
```

レビュー例:

| Severity | Inward-facing signal | Suggested outward-facing wording |
| --- | --- | --- |
| Revise | "current explanation direction" reads like a working note | "Recommended explanation" |
| Revise | "checked here" exposes work-session context | Remove unless the review itself matters to the reader |
| Polish | "later text can be inserted" sounds operational and rough | "Text for placement in PowerPoint can be generated separately" |

書き換え例:

```text
The recommended explanation is to send the ZIP package and note that PowerPoint placement text can be generated separately for titles, labels, annotations, and source notes.
```

### リポジトリ構成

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

Codex スキル本体は `skill/review-outward-language/` です。README と `examples/` は公開リポジトリ上の説明用ファイルです。

### ライセンス

ライセンスはまだ設定していません。

第三者による再利用を明確に許可する場合は、MIT、Apache-2.0 など、目的に合うライセンスを追加してください。

---

## English

`review-outward-language` is a Codex skill for reviewing whether a shareable output still contains inward-facing, draft-like, author-centric, or private working-context phrasing.

It does more than keyword matching. It reviews whether the wording reads naturally as outward-facing communication, based on the intended reader, sharing context, and document stance.

### What It Does

Use this skill to review wording such as:

- language that reads like an internal memo rather than a finished explanation
- author-centric wording that focuses on how the work was created instead of what the reader receives
- temporary or draft-like headings, filenames, and attachment descriptions
- hidden context such as chats, local paths, generated URLs, logs, or prior corrections
- process-heavy explanations that distract from the actual deliverable
- wording that assumes the reader already knows the work history

The goal is not to make every document formal. The goal is to make the output intelligible, appropriate, and complete for its intended reader.

### Install

Copy the skill folder into your Codex skills directory.

Windows PowerShell:

```powershell
Copy-Item -Recurse .\skill\review-outward-language "$env:USERPROFILE\.codex\skills\review-outward-language"
```

macOS / Linux:

```bash
cp -R ./skill/review-outward-language ~/.codex/skills/review-outward-language
```

Restart Codex or refresh the skill list if needed.

### Usage

Invoke the skill when reviewing any output that may be shared externally:

```text
Use $review-outward-language to review this draft for inward-facing phrasing and suggest outward-facing revisions.
```

You can use it with plain text, email drafts, report sections, slide text, attachment lists, filenames, README files, proposals, or other shareable materials.

### Example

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

### Repository Layout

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

### License

No license has been selected yet.

Before encouraging third-party reuse, add an explicit license such as MIT, Apache-2.0, or another license appropriate for your intended use.
