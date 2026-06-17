# douyin-doctor Handoff

## Goal

Build a local-first provider that prepares Douyin content for Doctor/Codex-style
agents. A user gives Douyin share links; the tool resolves them, parses public
metadata, downloads public media assets when explicitly requested, and emits
Markdown KV plus machine-readable manifests.

## Repository

- Local path: `/Users/gengrf/douyin-doctor`
- CLI scripts: `doctor-douyin`, `douyin-doctor`
- Main module: `src/douyin_doctor/cli.py`
- Optional parser adapter: `scripts/douyin_tiktok_api_parse_one.py`

## Current Features

- `init`: create output workspace
- `sync`: ingest share lines or URLs
- `profile`: regenerate user profile
- `report`: regenerate ingestion report
- short-link resolution for `v.douyin.com`
- optional parser adapter for `Evil0ctal/Douyin_TikTok_Download_API`
- durable asset download with `--download-assets`
- generated artifacts:
  - `manifests/douyin_videos.jsonl`
  - `manifests/douyin_authors.jsonl`
  - `manifests/douyin_assets.jsonl`
  - `manifests/failures.jsonl`
  - `extracted/douyin/*.md`
  - `media/douyin/<source-key>/...`
  - `indexes/douyin.sqlite`
  - `profiles/douyin_user_profile.md`
  - `reports/douyin_ingestion_report.md`

## Verified Local Run

Two real Douyin examples were processed locally before extraction into this repo:

- image/note example:
  - source key: `douyin:note:7638946075445560531`
  - assets: 1 cover + 12 images
- video example:
  - source key: `douyin:video:7648893690362055977`
  - author: `TooGraph图图`
  - topic tags: `AI`, `agent`, `工作流`, `开源项目`
  - assets: 1 cover + 3 mp4 links

The generated user data is intentionally not committed.

## Safety Boundaries

- Do not commit `doctor-douyin-data/`, downloaded media, browser cookies, or raw
  private account data.
- `--download-assets` is explicit because it persists third-party media locally.
- BGM metadata is captured, but audio is not downloaded by default.
- The current parser handles public content only. Private liked/collected/history
  ingestion needs an explicit user-authorized cookie flow.

## Next Implementation Steps

1. Add `transcribe` command:
   - extract audio from local mp4 via `ffmpeg`
   - write `media/douyin/<source-key>/audio/*.m4a`
   - run local ASR via `mlx-whisper` or `whisper.cpp`
   - emit `manifests/douyin_transcripts.jsonl`
   - update Markdown KV with transcript paths/text

2. Add OCR/frame pipeline:
   - sample frames from local mp4
   - OCR images and frames
   - emit visual evidence Markdown sections

3. Add user-authorized batch providers:
   - homepage posts
   - likes
   - collections
   - browsing history if available

4. Add Doctor import command:
   - package `extracted/douyin/*.md` as a hot context source
   - optionally index manifests and transcripts into cold storage

## Test Commands

```bash
uv sync
uv run pytest -q
uv run doctor-douyin init --out /tmp/douyin-doctor-data
```

For live parsing, keep `Evil0ctal/Douyin_TikTok_Download_API` cloned locally and
run:

```bash
uv run doctor-douyin sync \
  --source /path/to/urls.txt \
  --parser douyin-tiktok-api \
  --parser-repo /Users/gengrf/Code/research/Douyin_TikTok_Download_API \
  --download-assets \
  --out ~/doctor-douyin-data
```
