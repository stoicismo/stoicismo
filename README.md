# Gabriel — Fedora

High school student studying computer science. Parsers, indexes, HTTP pipelines, and tools
that audit or watch other software. 

## Interests

Software engineering · defensive security · automation · HTTP and data
extraction · desktop applications · web exploitation · embedded · gnu/linux system

## Stack

Python · Go · SQLite · Fyne · HTTP tooling · html/css · more on telegram: unanimated

The repositories below are written in Python (standard library where it
suffices) and Go. I prefer small dependency footprints and code that can
be read in one sitting.

## Projects

**[lexicon](https://github.com/stoicismo/lexicon)** — local-first
full-text search library in Python. An incremental inverted index with a
small query language (phrases, field scoping, prefix search, `NOT`),
per-field BM25 ranking you can explain term by term, and checksummed
persistence.

**[gatehouse](https://github.com/stoicismo/gatehouse)** — offline security
auditor for nginx configuration files. A hand-written parser with
`include` splicing, nginx's real directive-inheritance semantics
(including the `add_header` replacement trap), and 22 checks reported
with file, line, context, and a fix.

**[driftwatch](https://github.com/stoicismo/driftwatch)** — watch public
web pages for meaningful changes. Robots.txt-aware fetching, per-host
rate limiting, conditional GETs with stored validators, bounded retries,
visible-text extraction, and SQLite snapshots with unified diffs.

**[loglens](https://github.com/stoicismo/loglens)** — desktop log viewer
in Go (Fyne). Backwards tail reads of large files, live polling with
rotation detection, level filtering, and a persisted dark/light theme
with translucent surfaces over a gradient backdrop.

### other repo

easy projects just for example.

## Elsewhere

- Website: [espone.dev](https://espone.dev)
- Telegram: [@unanimated](https://t.me/unanimated)

I am open to internship opportunities, collaborations, and professional
proposals. The fastest way to reach me is Telegram — tell me what you are
working on.
