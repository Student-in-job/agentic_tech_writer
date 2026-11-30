---
description: Export a service's or project's approved docs to Google Docs, PDF, Notion or Confluence
argument-hint: "<type: gdocs|pdf|notion|confluence> <source: service or project> <destination>"
---

Export documentation: `$ARGUMENTS`

Arguments — `<type> <source name> <destination>`:

- **type** — `gdocs` (Google Docs), `pdf`, `notion`, `confluence`. Accept the spoken forms too
  ("Google Docs", "PDF", "Notion", "Confluence").
- **source name** — a service or a project from `docs/registry.yaml`. A project exports every
  member service that has approved documents (services with only a card are skipped).
- **destination** — where to put it: a Google Drive folder (`gdocs`), a local directory (`pdf`),
  a parent page (`notion`), a space / parent page (`confluence`).

This is an **operator-initiated** export (AGENTS.md §4 — No Auto-Publish). The command itself is
the "go" for the named source and destination; anything beyond that (another destination, sharing,
deleting files that are already there) needs a separate confirmation. Markdown in `docs/` stays the
source of truth — never edit the exported copies.

## What gets produced

```
<destination>/docs/<project>/services/<service>/
    <service> — оглавление.<ext>     table of contents with links to every file
    <Type>/<document>.<ext>          one folder per document type: API, Architecture, Requirements, …
    diagrams/<diagram>.drawio|.svg   every Mermaid diagram, as draw.io and SVG
```

When the operator names a folder that is **not** `docs/<project>/services/<service>/` (for
example `…/docs/mfo-core/modules/grki`), do not nest the default tree inside it: pass the Drive
root as the destination and the folder as `--service-dir "<relative path under the destination>"`
(single-service sources only). Use the same `--service-dir` on the `--links` re-run and on every
later re-export of that service, otherwise a second copy appears in the default location.

Every document carries its **version** (metadata table, footer, file properties). Documents
without a number show the schema snapshot or the revision date.

### Export rule — diagrams go in as ready-made pictures

A Mermaid diagram never reaches an exported document as source text or as live markup:

1. **Render first.** Every diagram is rendered before the documents are built (SVG + 2x PNG,
   `scripts/export_lib/diagrams.py`).
2. **Check the picture.** The rendered picture must contain the node labels of the source. If none
   of them made it into the picture, the export **stops** with an error naming the diagram; labels
   that are only partly missing are printed as `! <diagram>: в картинке не найдены подписи …` —
   treat such a line as a defect and fix the source before publishing.
3. **Embed the picture.** DOCX **and PDF** embed the pre-rendered PNG. The SVG and draw.io files go
   to `diagrams/` next to the documents.
4. **Look at it.** After an export, open at least the pages with diagrams (or render them to an
   image) before reporting the export as done — a diagram can be syntactically valid and still
   unreadable.

Known trap: a node label that starts with `1. ` or `1) ` is parsed by Mermaid as a Markdown list and
the node is drawn **empty**. Write `Шаг 1. …` (see the `diagram-builder` skill).

**Pictures of the document itself** (`![alt](path)` — screenshots) follow the same rule: the file is
taken from the folder of the source `.md` and embedded in DOCX and PDF; an all-italic line right
under the picture becomes its caption (otherwise the alt text does). A reference that does not
resolve to a file **stops the export** with an error naming the document and the missing file
(`AGENTS.md` → *Images*), also on `--dry-run`. The original files are not altered; a screenshot is
scaled to at most 100 mm of height in PDF so two of them share a page.
The Notion / Confluence Markdown bundle does not carry these files yet.

## Procedure

1. **Check the transport first.** If it is missing, stop and say exactly what is missing — do
   not switch to another transport.

   | type | needs |
   |------|-------|
   | `gdocs` | Google Drive for desktop (the Drive mount) **and** the Google Drive MCP connector |
   | `pdf` | Chrome or Edge installed (headless printing) |
   | `notion` | Notion MCP connector |
   | `confluence` | `confluence-publish` skill prerequisites (base URL, space, token in the environment) |

   Diagram rendering needs Chrome/Edge and network access to the Mermaid CDN for every type.

2. **Dry-run** and show the plan:
   `python scripts/docs_export.py <type> <source> "<destination>" --dry-run`

3. **Export** — run the same command without `--dry-run`. The script builds everything in
   `out/export/<type>/<source>/` and writes `manifest.json` there.

4. **Type-specific transport**

   - **gdocs** — the script copies the tree into the synced Drive folder. Links need Drive URLs:
     1. wait for the sync, then list the exported files with the Drive MCP (`search_files`,
        `parentId = '<folder id>'`, folder by folder);
     2. write a JSON file in the scratchpad: `{"docs/<project>/…/<file>": {"id": "…", "url": "…"}}`
        — keys are the `path` values from `manifest.json`;
     3. re-run with `--links <file>` — the table of contents and cross-references between
        documents get real links. Overwriting keeps the Drive file ids, so links stay valid.
   - **pdf** — the script writes the tree to the destination directory; nothing else to do.
   - **notion** — for each document in `manifest.json` create or update a page under the
     destination parent with the Notion MCP, using the normalised Markdown from the bundle;
     upload diagrams as images. Consult `publish/publish-map.yaml` for create-vs-update.
   - **confluence** — hand each bundle document to the `confluence-publish` skill.

5. **Record & report** — ids / urls go to `publish/publish-map.yaml` (the script does this for
   `gdocs --links`; for Notion / Confluence write them after the MCP calls). Report the root
   link, what was created vs. updated, and anything skipped.
