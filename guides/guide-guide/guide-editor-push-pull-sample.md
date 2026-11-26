---
title: "guide-editor-push-pull-sample"
pageId: "6b08199148fea8ce9419b8fb"
---

# Guide editor push/pull sample

DUMMY content for manual verification. No real accounts, tokens or customer information.

## How to use this file

1. Create a temporary guide/page and paste this whole file into its **Markdown tab**. Switch to **Editor** and confirm the custom components appear. The `bn:` fences below are the editor's existing custom-block format. Direct file import and GitHub pull currently use a different parser, so they are separate checks.

2. Save the page. Follow the additional editor-only checks at the end, especially uploading an image from your computer and adding nested content.

3. Publish the version if your source-control selection requires published content. Push only this temporary guide to a test repository/branch.

4. Inspect the Markdown and image assets in GitHub. Compare every `Cxx` marker and the additional `Nxx` markers. Check actual text/image/code content separately from component styling.

5. Pull into a separate temporary guide/page so the original remains available for comparison. Record missing content and components that return as plain text, lists or code blocks.

6. Download the original guide as PDF and compare the same markers.

This sample covers all **21 currently enabled insert-menu entries**. It intentionally excludes disabled menu items such as Mermaid, Video Embed, Tabs, Columns, Update and the separate Expandable component. Toggle is enabled and included.

**Known round-trip boundary:** the readable GitHub export converts custom blocks to standard Markdown; the GitHub pull parser does not reconstruct every custom component. This file is a coverage checklist, not a claim that every component already survives push/pull unchanged. Toolbar-only features and nested custom-block children require the editor actions listed at the end.

## C01 — Paragraph and inline formatting

DUMMY-C01: A plain paragraph with **bold**, *italic*, ***bold italic***, ~~strikethrough~~, `inline_code`, an [inline link](https://example.com/dummy-docs), and Unicode: café, 日本語, ✓.

Literal characters: less than `<`, greater than `>`, ampersand `&`, pipe `|`, braces `{}`, brackets `[]`, and backticks.

This is a second paragraph. It must stay separate from the first.

# C02 — Heading 1

DUMMY-C02: Text below a level-one heading.

## C03 — Heading 2

DUMMY-C03: Text below a level-two heading.

### C04 — Heading 3

DUMMY-C04: Text below a level-three heading.

## C05 — Quote

> DUMMY-C05: Quote content must remain visible after push, pull and PDF export.
> A second paragraph inside the quote.

## C06 — Bullet list

* DUMMY-C06-A: First bullet.

* DUMMY-C06-B: Second bullet with **bold text**.

* DUMMY-C06-C: Third bullet with an [example link](https://example.com/dummy-list).

## C07 — Numbered list

1. DUMMY-C07-A: Create a draft.

2. DUMMY-C07-B: Review the content.

3. DUMMY-C07-C: Publish the test version.

## C08 — Check list

* [ ] DUMMY-C08-A: Pending item.

* [x] DUMMY-C08-B: Completed item.

* [ ] DUMMY-C08-C: Another pending item.

## C09 — Image

The following self-contained PNG should display a blue-and-green checkerboard. Its caption is DUMMY-C09. This exercises embedded-image export. Also upload an image through the editor for the storage-backed image check below.

![DUMMY-C09: Blue and green checkerboard](../.docuwiz-assets/428efc83d5a5e9f8359fd9bdb9071c4e5165faa160e8f8a6d902bfd7016a2efa.png)

## C10 — Code block

The JavaScript block intentionally contains two blank lines. Compare whitespace and punctuation after the round trip.

```javascript
// DUMMY-C10-JS
const example = { status: "ready", count: 2 };


console.log(example.status, example.count);
```

```json
{
  "marker": "DUMMY-C10-JSON",
  "enabled": true,
  "items": ["alpha", "beta"]
}
```

```bash
# DUMMY-C10-SHELL: sample text only
printf '%s\n' 'push/pull sample'
```

## C11 — Math

Check both display and inline modes.

```bn:mathBlock
{
  "formula": "E = mc^2",
  "display": true
}
```

```bn:mathBlock
{
  "formula": "\\frac{a+b}{2}",
  "display": false
}
```

## C12 — Code group

All three tabs must retain their filename, language and code. GitHub may show them as separate code blocks.

```bn:codeGroup
{
  "tabs": "[{\"id\": \"dummy-code-1\", \"filename\": \"DUMMY-C12-request.ts\", \"language\": \"TypeScript\", \"code\": \"// DUMMY-C12-TS\\nconst response = { status: 200 };\\n\\nconsole.log(response.status);\"}, {\"id\": \"dummy-code-2\", \"filename\": \"DUMMY-C12-response.json\", \"language\": \"JSON\", \"code\": \"{\\n  \\\"marker\\\": \\\"DUMMY-C12-JSON\\\",\\n  \\\"success\\\": true\\n}\"}, {\"id\": \"dummy-code-3\", \"filename\": \"DUMMY-C12-script.py\", \"language\": \"Python\", \"code\": \"# DUMMY-C12-PY\\nprint(\\\"Every code tab must survive\\\")\"}]"
}
```

## C13 — Callouts / notes

All six selectable variants are included. Check title and body independently. Add nested blocks to the first note using the editor-only checks below.

```bn:callout
{
  "variant": "note",
  "title": "DUMMY-C13-NOTE: Note",
  "__content": "DUMMY-C13-NOTE-BODY: This callout body must remain visible."
}
```

```bn:callout
{
  "variant": "info",
  "title": "DUMMY-C13-INFO: Info",
  "__content": "DUMMY-C13-INFO-BODY: This callout body must remain visible."
}
```

```bn:callout
{
  "variant": "tip",
  "title": "DUMMY-C13-TIP: Tip",
  "__content": "DUMMY-C13-TIP-BODY: This callout body must remain visible."
}
```

```bn:callout
{
  "variant": "warning",
  "title": "DUMMY-C13-WARNING: Alert",
  "__content": "DUMMY-C13-WARNING-BODY: This callout body must remain visible."
}
```

```bn:callout
{
  "variant": "danger",
  "title": "DUMMY-C13-DANGER: Danger",
  "__content": "DUMMY-C13-DANGER-BODY: This callout body must remain visible."
}
```

```bn:callout
{
  "variant": "check",
  "title": "DUMMY-C13-CHECK: Check",
  "__content": "DUMMY-C13-CHECK-BODY: This callout body must remain visible."
}
```

## C14 — Cards

Two orientations are included. Check the image, title, description, action label and destination.

```bn:card
{
  "title": "DUMMY-C14-VERTICAL",
  "description": "DUMMY-C14-VERTICAL-BODY: Card description text.",
  "imagePath": "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAPAAAABQCAIAAACoK28rAAABdElEQVR4nO3SAQ2AMBAEwVdRB5jBRqUhDxPIaLJMcgbmsnPt98jWcx8Zb9s7fwPztr2C5k15Bc2b8gqaN+UVNG/KK2jelFfQvCmvoHlTXkHzpryC5k15Bc2b8gqaN+UVNG/KK2jelFfQvCmvoHlTXkHzpryC5k15Bc2b8gqaN+UVNG/KK2jelFfQvCmvoHlTXkHzpryC5k15Bc2b8gqaN+UVNG/KK2jelFfQvCmvoHlTXkHzpryC5k15Bc2b8gqaN+UVNG/KK2jelFfQvCnvOJq35BU0b8oraN6UV9C8Ka+geVNeQfOmvILmTXkFzZvyCpo35RU0b8oraN6UV9C8Ka+geVNeQfOmvILmTXkFzZvyCpo35RU0b8oraN6UV9C8Ka+geVNeQfOmvILmTXkFzZvyCpo35RU0b8oraN6UV9C8Ka+geVNeQfOmvILmTXkFzZvyCpo35RU0b8oraN6UV9C8Ka+geVNeQfOmvILmTXkFzZvyfndjTmV4cub0AAAAAElFTkSuQmCC",
  "callToAction": "Open dummy documentation",
  "url": "https://example.com/dummy-card",
  "isHorizontal": false,
  "icon": "📄"
}
```

```bn:card
{
  "title": "DUMMY-C14-HORIZONTAL",
  "description": "DUMMY-C14-HORIZONTAL-BODY: Card description text.",
  "imagePath": "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAPAAAABQCAIAAACoK28rAAABdElEQVR4nO3SAQ2AMBAEwVdRB5jBRqUhDxPIaLJMcgbmsnPt98jWcx8Zb9s7fwPztr2C5k15Bc2b8gqaN+UVNG/KK2jelFfQvCmvoHlTXkHzpryC5k15Bc2b8gqaN+UVNG/KK2jelFfQvCmvoHlTXkHzpryC5k15Bc2b8gqaN+UVNG/KK2jelFfQvCmvoHlTXkHzpryC5k15Bc2b8gqaN+UVNG/KK2jelFfQvCmvoHlTXkHzpryC5k15Bc2b8gqaN+UVNG/KK2jelFfQvCnvOJq35BU0b8oraN6UV9C8Ka+geVNeQfOmvILmTXkFzZvyCpo35RU0b8oraN6UV9C8Ka+geVNeQfOmvILmTXkFzZvyCpo35RU0b8oraN6UV9C8Ka+geVNeQfOmvILmTXkFzZvyCpo35RU0b8oraN6UV9C8Ka+geVNeQfOmvILmTXkFzZvyCpo35RU0b8oraN6UV9C8Ka+geVNeQfOmvILmTXkFzZvyfndjTmV4cub0AAAAAElFTkSuQmCC",
  "callToAction": "Open dummy documentation",
  "url": "https://example.com/dummy-card",
  "isHorizontal": true,
  "icon": "📄"
}
```

## C15 — Badges

Check the single badge, multiple badges in a row and multiple badges in a column.

```bn:badge
{
  "mode": "single",
  "direction": "row",
  "label": "DUMMY-C15-SINGLE",
  "colorIndex": 0,
  "chips": "[]"
}
```

```bn:badge
{
  "mode": "multiple",
  "direction": "row",
  "label": "DUMMY-C15",
  "colorIndex": 0,
  "chips": "[{\"label\": \"DUMMY-C15-ROW-A\", \"colorIndex\": 1}, {\"label\": \"DUMMY-C15-ROW-B\", \"colorIndex\": 2}]"
}
```

```bn:badge
{
  "mode": "multiple",
  "direction": "column",
  "label": "DUMMY-C15",
  "colorIndex": 0,
  "chips": "[{\"label\": \"DUMMY-C15-COLUMN-A\", \"colorIndex\": 1}, {\"label\": \"DUMMY-C15-COLUMN-B\", \"colorIndex\": 2}]"
}
```

## C16 — Steps

The ordered example includes a step image and two substeps, one with an image. Check the substep text and captions as well as the top-level steps.

```bn:steps
{
  "listType": "ordered",
  "steps": "[{\"id\": \"dummy-step-1\", \"title\": \"DUMMY-C16-STEP-1\", \"content\": \"DUMMY-C16-STEP-1-BODY: Prepare the dummy configuration.\", \"image\": \"data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAPAAAABQCAIAAACoK28rAAABdElEQVR4nO3SAQ2AMBAEwVdRB5jBRqUhDxPIaLJMcgbmsnPt98jWcx8Zb9s7fwPztr2C5k15Bc2b8gqaN+UVNG/KK2jelFfQvCmvoHlTXkHzpryC5k15Bc2b8gqaN+UVNG/KK2jelFfQvCmvoHlTXkHzpryC5k15Bc2b8gqaN+UVNG/KK2jelFfQvCmvoHlTXkHzpryC5k15Bc2b8gqaN+UVNG/KK2jelFfQvCmvoHlTXkHzpryC5k15Bc2b8gqaN+UVNG/KK2jelFfQvCnvOJq35BU0b8oraN6UV9C8Ka+geVNeQfOmvILmTXkFzZvyCpo35RU0b8oraN6UV9C8Ka+geVNeQfOmvILmTXkFzZvyCpo35RU0b8oraN6UV9C8Ka+geVNeQfOmvILmTXkFzZvyCpo35RU0b8oraN6UV9C8Ka+geVNeQfOmvILmTXkFzZvyCpo35RU0b8oraN6UV9C8Ka+geVNeQfOmvILmTXkFzZvyfndjTmV4cub0AAAAAElFTkSuQmCC\", \"imageCaption\": \"DUMMY-C16-STEP-IMAGE\", \"subListType\": \"unordered\", \"subSteps\": [{\"id\": \"dummy-substep-1\", \"title\": \"DUMMY-C16-SUBSTEP-1\", \"content\": \"DUMMY-C16-SUBSTEP-1-BODY: Review the first detail.\"}, {\"id\": \"dummy-substep-2\", \"title\": \"DUMMY-C16-SUBSTEP-2\", \"content\": \"DUMMY-C16-SUBSTEP-2-BODY: Review the second detail.\", \"image\": \"data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAPAAAABQCAIAAACoK28rAAABdElEQVR4nO3SAQ2AMBAEwVdRB5jBRqUhDxPIaLJMcgbmsnPt98jWcx8Zb9s7fwPztr2C5k15Bc2b8gqaN+UVNG/KK2jelFfQvCmvoHlTXkHzpryC5k15Bc2b8gqaN+UVNG/KK2jelFfQvCmvoHlTXkHzpryC5k15Bc2b8gqaN+UVNG/KK2jelFfQvCmvoHlTXkHzpryC5k15Bc2b8gqaN+UVNG/KK2jelFfQvCmvoHlTXkHzpryC5k15Bc2b8gqaN+UVNG/KK2jelFfQvCnvOJq35BU0b8oraN6UV9C8Ka+geVNeQfOmvILmTXkFzZvyCpo35RU0b8oraN6UV9C8Ka+geVNeQfOmvILmTXkFzZvyCpo35RU0b8oraN6UV9C8Ka+geVNeQfOmvILmTXkFzZvyCpo35RU0b8oraN6UV9C8Ka+geVNeQfOmvILmTXkFzZvyCpo35RU0b8oraN6UV9C8Ka+geVNeQfOmvILmTXkFzZvyfndjTmV4cub0AAAAAElFTkSuQmCC\", \"imageCaption\": \"DUMMY-C16-SUBSTEP-IMAGE\"}]}, {\"id\": \"dummy-step-2\", \"title\": \"DUMMY-C16-STEP-2\", \"content\": \"DUMMY-C16-STEP-2-BODY: Complete the review.\"}]"
}
```

```bn:steps
{
  "listType": "unordered",
  "steps": "[{\"id\": \"dummy-unordered-1\", \"title\": \"DUMMY-C16-UNORDERED-A\", \"content\": \"First unordered step body.\"}, {\"id\": \"dummy-unordered-2\", \"title\": \"DUMMY-C16-UNORDERED-B\", \"content\": \"Second unordered step body.\"}]"
}
```

## C17 — Toggle

Add a child paragraph and image inside this toggle in Editor mode. The Markdown importer initializes the toggle heading but does not encode its children.

```bn:toggleListItem
{
  "__content": "DUMMY-C17: Expand this toggle"
}
```

## C18 — Icon

Check three sizes: small, medium and large.

```bn:iconBlock
{
  "icon": "🔑",
  "size": "small"
}
```

```bn:iconBlock
{
  "icon": "✅",
  "size": "medium"
}
```

```bn:iconBlock
{
  "icon": "🚀",
  "size": "large"
}
```

## C19 — Divider / line break

DUMMY-C19-BEFORE: A divider should appear below this paragraph.

***

DUMMY-C19-AFTER: This paragraph must remain below the divider.

## C20 — Table

| Marker      | Name         | Description                                                 | Example                   |
| ----------- | ------------ | ----------------------------------------------------------- | ------------------------- |
| DUMMY-C20-A | **Required** | Cell with bold formatting                                   | `GET /dummy`              |
| DUMMY-C20-B | *Optional*   | Cell with an [inline link](https://example.com/dummy-table) | `status=ready`            |
| DUMMY-C20-C | Unicode      | café / 日本語 / ✓                                              | A \| B                    |
| DUMMY-C20-D | Empty value  |                                                             | No value in previous cell |

Add a separate merged-cell table manually for the additional check below. Ordinary Markdown tables cannot describe merged cells.

## C21 — Link component

This is the standalone link component, separate from the inline links above.

```bn:addLink
{
  "href": "https://example.com/dummy-link?source=guide&check=push-pull",
  "label": "DUMMY-C21: Open dummy documentation"
}
```

## Additional editor-only checks

Complete these in Editor mode before pushing. Do not switch back through the Markdown tab afterward: that converter currently does not preserve every nested custom-block structure.

* **N01 — Uploaded image:** upload a PNG/JPEG/WebP from your computer and set the caption to `DUMMY-N01-UPLOADED-IMAGE`. This checks actual GridFS/connector storage and repository asset links; the embedded checkerboard alone does not exercise storage access.

* **N02 — Nested callout:** inside the first Note, add a paragraph labelled `DUMMY-N02-NOTE-BODY`, an uploaded image captioned `DUMMY-N02-NOTE-IMAGE`, a small table containing `DUMMY-N02-NOTE-TABLE`, and a code block containing `DUMMY_N02_NOTE_CODE`.

* **N03 — Nested lists:** indent a bullet and a numbered item below a parent. Add an image and a table beneath a list item. Check that nesting and content survive separately.

* **N04 — Toggle children:** add `DUMMY-N04-TOGGLE-BODY` and an uploaded image inside C17, then collapse it. Export should not lose content just because it is collapsed in the editor.

* **N05 — Merged cells:** create a 3×3 table, merge two header cells horizontally and two body cells vertically. Add `DUMMY-N05-MERGED-HEADER` and `DUMMY-N05-MERGED-BODY`. GitHub Markdown may flatten spans; the text must remain.

* **N06 — Toolbar formatting:** apply underline, text color, background color and alignment using the toolbar. Record whether these styling choices survive, separately from the text itself.

* **N07 — Bookmark:** use the bookmark control to mark some text and add a bookmark link elsewhere in the page. Do this in the editor so it generates real block IDs.

* **N08 — Comments:** add a test comment if you want to verify collaboration behavior. Comments and review state are not document blocks and are not represented by this Markdown fixture.

## Push/pull comparison checklist

* [ ] Original editor shows every C01–C21 example as intended.

* [ ] Six callout titles and all six bodies remain visible.

* [ ] All three code-group tabs retain their code and filenames.

* [ ] Standalone images, card images, step images and substep images remain visible.

* [ ] Step and substep titles, text and captions remain present.

* [ ] Table cells retain their text, formatting and links; merged-cell content is not lost.

* [ ] Checked/unchecked values and list nesting are compared.

* [ ] Toggle and nested callout content are compared even when initially collapsed.

* [ ] Repository image links resolve from the Markdown file's folder.

* [ ] Pull into a separate guide preserves content; any loss of native component type is recorded separately.

* [ ] PDF includes all expected content; unsupported components or missing content are recorded.

* [ ] No real customer data or credentials were used.

DUMMY-END: If this final marker is missing, check whether the document was truncated.

> \[!NOTE]
>
> ndvjkdsvjdsdsjkvdsnvld
