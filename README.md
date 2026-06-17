# douyin-doctor

`douyin-doctor` turns Douyin share links into local, agent-readable context:

- Markdown KV files for Codex/Claude/Cursor-style agents
- JSONL manifests for videos, authors, assets, and failures
- SQLite index for local lookup
- durable local media files for public cover/image/video URLs

It is local-first. It does not commit or upload generated user data.

## Quick Start

```bash
uv sync

uv run doctor-douyin init \
  --out ~/doctor-douyin-data

uv run doctor-douyin sync \
  --source ~/doctor-douyin-data/urls.txt \
  --download-assets \
  --out ~/doctor-douyin-data
```

The built-in parser adapter uses a local checkout of
`Evil0ctal/Douyin_TikTok_Download_API` when available:

```bash
uv run doctor-douyin sync \
  --source urls.txt \
  --parser douyin-tiktok-api \
  --parser-repo /Users/gengrf/Code/research/Douyin_TikTok_Download_API \
  --download-assets
```

## Outputs

```text
doctor-douyin-data/
  manifests/
    douyin_videos.jsonl
    douyin_authors.jsonl
    douyin_assets.jsonl
    failures.jsonl
  extracted/douyin/*.md
  media/douyin/<source-key>/
  indexes/douyin.sqlite
  profiles/douyin_user_profile.md
  reports/douyin_ingestion_report.md
```

## Current Scope

Implemented:

- share-link extraction and short-link resolution
- public metadata parsing through an optional GitHub adapter
- Markdown KV generation
- cover/image/video download with incremental skip
- JSONL manifests, SQLite, profile, and report generation

Not implemented yet:

- login/cookie-based liked/collected/history ingestion
- audio extraction from mp4
- ASR transcription
- OCR and frame understanding

See [HANDOFF.md](docs/HANDOFF.md) for the current state and next steps.
