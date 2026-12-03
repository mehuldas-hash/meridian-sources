# Meridian sample project: sources

Meridian Health is a made-up client used to practise the Koru delivery playbook. Names and numbers are invented.

This repo is the starting material for the Frame stage. The Koru delivery studio reads everything under `sources/` and turns it into the evidence ledger.

## Layout

| Path | What it holds |
|---|---|
| `sources/` | Everything the client gave us, unedited. One file per document, numbered in the order it arrived |
| `sources/12-meridian-ui/` | The client's partial UI in code: tokens, components, gallery |

## Rules

- Files in `sources/` are never edited after they land. If the client sends a new version, add it as a new file.
- Text formats only for now (.md, .txt, .csv, .html). The studio cannot read PDFs, decks or images yet.
- No real client or member data in this repo.
