# Buzz Archive Workspace

Clean archive system for 300+ recordings, some 1-3 hours long.

## Architecture

- Buzz whisper.cpp Vulkan: main transcription on Jacob AMD GPU.
- Buzz speaker identification: MSDD or Sortformer, exact speaker count when known, Auto when unknown.
- PowerShell 7: install, folders, inventory, batch queue, resume, search, quality, secret scan, backup.
- Python venv in Documents\Buzz\.venv: PANNs sound events, SpeechBrain ECAPA voiceprints, faster-whisper fallback, indexing helpers.

## Folder layout

```text
Documents\Buzz\
  Recordings\Originals   untouched originals
  Recordings\Incoming    Buzz folder watch target
  Transcripts            Buzz output/export target
  Inventory
  Logs
  Sounds
  Voiceprints
  Index
  Backup
  Scripts
  buzz-workspace.json
```

## Scripts

- `Initialize-BuzzWorkspace.ps1` - create Documents\Buzz folders and config.
- `Install-BuzzArchive.ps1` - winget PowerShell 7, Python 3.12, ffmpeg, ripgrep, SQLite; create Python venv; install torch, torchaudio, SpeechBrain, panns-inference, faster-whisper, librosa, pandas, soundfile.
- `Test-Install.ps1` - check tools, Buzz location, Python packages.
- `Get-RecordingInventory.ps1` - duration, size, codec, priority, optional SHA256 duplicates.
- `Invoke-BuzzBatch.ps1` - Buzz CLI batch, speaker labels, TXT/SRT, skip finished, resume, CSV log, dry run, limit.
- `Merge-SoundEvents.ps1` - merge timestamped sound events like *keys jingle jangle* or *shart* into transcript copy.
- `Search-Transcripts.ps1` - search all transcripts.
- `Test-TranscriptQuality.ps1` - tiny files, repeated lines, speaker explosions.
- `Find-TranscriptSecrets.ps1` - count possible secrets without printing values.
- `Backup-Transcripts.ps1` - copy and hash-verify backup.

## Safe order

```powershell
pwsh -ExecutionPolicy Bypass -File .\Initialize-BuzzWorkspace.ps1
pwsh -ExecutionPolicy Bypass -File .\Install-BuzzArchive.ps1
pwsh -ExecutionPolicy Bypass -File .\Test-Install.ps1
```

Then inventory, dry run one file, real test one short file, real test one 1-hour file, priority queue, full overnight batch, quality scan, secret scan, backup, search/index.

## Checked limits

- Buzz CLI speaker options `--identify-speakers`, `--speaker-count`, `--speaker-diarizer` are documented for Buzz 1.4.6+. Verify installed Buzz version before batch. If installed version is older, use GUI Identify speakers or update Buzz.
- Buzz Windows installer is unsigned and release packaging can require multiple files. Install/update Buzz manually from official releases; installer script does not silently run it.
- Speaker names are per file in Buzz. Cross-file real names need voiceprint matching pass.
- Sound labels need separate audio-event model. Whisper mainly transcribes speech.
- Original recordings are never modified, moved, renamed, or deleted by these scripts.
- Review secret-scan flags before sharing transcripts.


## Buddy team

- Ollama: local LLM summaries and extraction. Installer pulls `gpt-oss:20b` by default, about 14 GB download, sized for Jacob 16 GB VRAM. Use `-SkipOllamaModel` to skip or `-OllamaModel <tag>` to change.
- Obsidian: markdown vault face for transcripts and summaries.
- `team/detect_sounds.py` - PANNs sound events CSV.
- `team/voiceprint_enroll.py` - SpeechBrain ECAPA voice enrollment.
- `team/build_index.py` - SQLite FTS transcript index.
- `team/summarize_transcript.py` - local Ollama summary.
- `team/export_obsidian.py` - export notes to Obsidian vault.


## Known holes to test

- Buzz version and CLI behavior on Jacob are unverified. Buzz may queue GUI work and return before output exists; batch script logs that state instead of pretending done.
- Whisper model download and Vulkan acceleration on RX 9070 XT need one-file speed test.
- Ollama AMD GPU use and context size need test with gpt-oss:20b.
- PANNs long-file memory and frame timing need chunking test on a 1-3 hour recording.
- Voiceprint enrollment exists; automatic matching and renaming across transcripts is next build.
- Ollama summary currently truncates very long transcripts; chunked summary is next build.
- Sound events merge as index first; inline SRT interleaving is next build.
- Backup must go to a different physical drive, not only Documents\Buzz\Backup.
- Disable sleep during overnight batch or queue will pause.
