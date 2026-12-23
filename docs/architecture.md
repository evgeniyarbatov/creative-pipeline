# Architecture

```
transcript .txt ─► transcript agent ─► memory.json ─► memory.md ─► tags agent ─► tags.txt
                   (extraction)        (validated)    (mirror)     (derivation)
```

For each transcript, `scripts/extract_pipeline.py`:

1. Skips it if it is empty or its outputs already exist.
2. Runs the transcript agent on a local Ollama model, with settings that leave room for long, literal output.
3. Parses and validates the reply in `scripts/memory_schema.py`. A malformed reply is an error, not a saved file.
4. Writes `memory.json`, the primary artifact, and `memory.md`, a readable mirror of it.
5. Runs the tags agent on `memory.md` and normalises its output into `tags.txt`.

Agents and their prompts are YAML files in `agents/`, loaded and checked by `scripts/agent_config.py` and `scripts/task_config.py`. Changing what is extracted usually means editing `agents/transcript.yaml` and the schema together.

## Decisions

- **Structured memory before anything derived**, so later steps can't drift from the transcript.
- **Local models only.** Transcripts are private and stay on the machine.
- **Transcripts and outputs live outside the repo**, by default in `~/Documents/art-talks`.

The principles behind the output are in [philosophy.md](philosophy.md).
