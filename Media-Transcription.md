# Media Transcription

nab turns speech in audio and video files into text on your own machine, without an API key.

## What you need

- A Mac with Apple Silicon. The standard builds have no speech backend for other systems.
- The speech program FluidAudio. `nab models fetch fluidaudio` downloads its source and builds it, so you need `git` and Apple's Swift tools.
- `ffmpeg` for everything except WAV files, and `yt-dlp` for media URLs.

On other systems, build nab from source with the feature `analyze-sherpa` or `analyze-whisper`, then run `nab models fetch sherpa-onnx` or `nab models fetch whisper`.

## Transcribe a file

```bash
nab models fetch fluidaudio

nab analyze interview.mp4
nab analyze interview.mp4 --diarize
nab analyze talk.mp4 --format srt -o talk.srt
```

`--diarize` marks who is speaking. The output is JSON unless you choose `markdown` or `srt`. The JSON includes the time of each word.

## Transcribe a URL

`nab fetch` recognises media addresses, such as YouTube, Vimeo, SoundCloud and direct links to audio or video files, and returns the transcript as markdown:

```bash
nab fetch "https://www.youtube.com/watch?v=<id>"
nab fetch https://example.com/episode.mp3 --language fi
```

Speakers are separated by default; `--no-diarize` turns that off. `--no-transcribe` fetches the page instead. If the transcription fails, nab fetches the page as usual.

## Speed

One measurement from the [README](https://github.com/MikkoParkkola/nab/blob/main/README.md#analyze): an English recording of 2 h 09 min took 59.6 seconds on a MacBook Pro with an M-series chip, about 131 times faster than real time. Your speed depends on the machine and the recording.

## From an AI client

The `analyze` tool of the [MCP server](MCP-Server) takes a local file. It has options the command line does not:

- `language`: a language hint, such as `fi`
- `include_embeddings`: with `diarize`, adds a voice vector for each speaker turn
- `active_reading`: asks the client's model to find references in the transcript, looks them up and adds footnotes. The client must support MCP sampling

## Manage models

```bash
nab models list
nab models update fluidaudio
nab models verify
```
