# Hardware

What the pipeline needs, what it was developed on, and what to expect
on other machines.

## Reference setup

| Role | Machine | Notes |
|---|---|---|
| Model host ("studio") | Mac Studio, M4 Max, 36 GB unified memory | Runs Ollama and the model. Also runs the pipeline in `local` mode. |
| Client ("macbook") | MacBook Pro, M3 Pro, 18 GB | Runs the pipeline code only. Sends every model call over the LAN to the Studio (`client` mode). |

A wired gigabit LAN joins the two. The pipeline streams text, so
bandwidth does not matter; a dropped connection does, which is why
calls have an inactivity timeout and retries (see `ENGINE.md`).

One machine is enough. Run everything on the host with `--machine studio`.

## Memory is the constraint

- The model (`qwen3.8:27b-mlx`) is about 18 GB on disk and in memory.
- On top of that Ollama needs room for the context window. The pipeline
  asks for `num_ctx` 65,536 tokens (`sourcecode/config.py`). The
  largest call in the reference runs (the Story pass) used 93% of that
  window, almost all of it the model's own thinking. Do not lower
  `num_ctx` without reading the context warning in `ENGINE.md`.
- An 18 GB machine cannot hold the 27B model plus that window, which is
  why the laptop runs as a client. Plan on 32 GB or more for the host.
- Do not run a second large model while a lesson is generating.
- Observed on the reference setup: heavy interactive work on the host
  during a run degraded how well the model followed the template rules.
  Run on the host and work from another machine.

## Timings (reference setup)

| Run | Typical time |
|---|---|
| Main lesson (seven days, six model passes plus self-review) | 30 to 45 minutes |
| Five-Minute lesson (seven days plus self-review) | about 10 minutes |
| Unit tests | a few seconds, no model needed |
| `--check` | seconds, generates nothing |

The Story pass varies the most (12 to 22 minutes) because the model
spends most of that time thinking. Run time is not a concern for a
weekly batch job; start it and walk away.

## Other hardware

- **Apple Silicon, 32 GB or more:** use the reference setup as is.
- **Apple Silicon, less memory:** use a smaller model. Change `FROM` in
  `pipeline-qwen38.modelfile` and `MODEL_NAME` in `sourcecode/config.py`.
  Expect the model to follow the template rules less reliably, and
  expect more corrections in the Spanish.
- **Linux or Windows with a GPU:** `*-mlx` models are Apple-only. Pick a
  non-MLX model that fits your VRAM, with the same edits as above.
  Nothing else in the pipeline is Apple-specific, except
  `reference.docx`/`toDocx.py`, which only need pandoc.
- **No local model at all:** the pipeline talks to Ollama's
  `/api/generate` endpoint and nothing else. See `LLM.md` for what a
  replacement must provide.
