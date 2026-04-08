# Media Transcription

`nab analyze` transcribes audio and video files locally using on-device multilingual ASR with speaker diarization. No API keys required.

## Quick Start

```bash
# Download the ASR model (~600 MB, one-time)
nab models fetch fluidaudio

# Transcribe a video
nab analyze interview.mp4

# Transcribe with speaker diarization
nab analyze interview.mp4 --diarize

# Word-level timestamps
nab analyze podcast.mp3 --word-timestamps

# Force a language
nab analyze talk.mp4 --language fi

# Output as SRT subtitles
nab analyze talk.mp4 --format srt -o talk.srt
```

## Backends

The default backend on macOS arm64 is **FluidAudio**, which runs Parakeet TDT v3 on the Apple Neural Engine.

| Backend | Platform | Languages | Diarization |
|---------|----------|-----------|-------------|
| `fluidaudio` (default on macOS arm64) | macOS arm64 | 25 EU languages, +zh/ja/ko/vi via Qwen3-ASR | PyAnnote community-1 |
| `sherpa-onnx` (Phase 3) | Linux/x86, macOS, Windows | Parakeet ONNX, 25+ langs | sherpa-onnx pyannote-seg-3.0 |
| `whisper-rs` (Phase 3) | Universal fallback | whisper-large-v3-turbo, 99 langs | none |

## Performance

Real numbers from a 2 h 09 m English audio file on MacBook Pro M-series:

| Metric | Value |
|--------|-------|
| Wall time | 59.6 s |
| Realtime factor | 131x |
| FluidAudio mean confidence | 97.18 % |
| Audio extraction (ffmpeg) | ~650x realtime |

## Speaker Diarization

The `--diarize` flag enables speaker identification via FluidAudio + PyAnnote community-1. Each segment is tagged with a speaker label.

```bash
nab analyze meeting.mp4 --diarize
```

### Speaker Embedding Export

The `--include-embeddings` flag exports 256-dimensional WeSpeaker vectors per speaker turn. These can be matched against a voiceprint database (e.g., hebb) to resolve speaker labels to names.

```bash
nab analyze interview.mp4 --diarize --include-embeddings
```

## Active Reading

The `--active-reading` flag uses MCP sampling to ask the host LLM to identify references mentioned in the transcript. Lookups are inlined as footnotes in the output.

```bash
nab analyze interview.mp4 --active-reading
```

This requires an MCP client that supports the `sampling/createMessage` capability (e.g., Claude Code).

## Model Management

```bash
nab models list                    # show installed models
nab models fetch fluidaudio        # download FluidAudio binary + Parakeet weights
nab models update fluidaudio       # check for upstream updates
nab models verify fluidaudio       # checksum + smoke test
```

Models are stored in `~/.local/share/nab/models/`.

## Output Formats

| Format | Flag | Description |
|--------|------|-------------|
| JSON | `--format json` (default) | Structured output with segments, timestamps, confidence, metadata |
| Markdown | `--format markdown` | Human-readable transcript |
| SRT | `--format srt` | SubRip subtitle format |

## MCP Tool

The `analyze` tool is available in the MCP server with full structured output. See [MCP Server](MCP-Server) for parameters.

## Prerequisites

- **ffmpeg** -- Required for audio extraction: `brew install ffmpeg`
- **FluidAudio model** -- Download via `nab models fetch fluidaudio`

See also: [CLI Reference](CLI-Reference) | [Architecture](Architecture)
