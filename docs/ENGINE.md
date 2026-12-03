# Engine

The engine is the code that turns a storyboard into lessons and keeps a
long run from being lost: Ollama as the model server, plus the pipeline's
own client, passes, checkpoints and exit codes.

## Ollama

The pipeline uses one Ollama endpoint, `POST /api/generate`, streamed.
`sourcecode/ollama_client.py` owns the call. Everything the rest of the
code sees is `commonFunctions.send_to_ollama()`, a thin wrapper.

Generation parameters travel in the request's `options` object
(`GENERATION_OPTIONS` in `config.py`): `temperature` 0.5, `num_ctx`
65,536, `num_predict` -1. Top-level keys are ignored by Ollama, so do
not move them. `top_k`, `top_p`, `min_p` and `repeat_penalty` come from
the Modelfile. `think` is deliberately not set (see `LLM.md`).

## Local mode and client mode

| Mode | Where the code runs | Where Ollama runs | Flag |
|---|---|---|---|
| `local` | the model host | `localhost:11434` | `--machine studio` |
| `client` | another computer | `HOST:11434` | `--machine macbook --studio-ip HOST` |

`config.py` can detect the machine from `$HOME` and the hostname, or you
can always pass `--machine`. See `SETUP.md`, step 3, for the
placeholders to change.

To serve Ollama to other computers: `OLLAMA_HOST=0.0.0.0 ollama serve`,
then allow the port through the firewall. Only do this on a network you
trust; Ollama has no login.

## One model call at a time

The Main lesson is built in passes, each a separate call whose
instructions come only from the rule blocks it needs (`rule_utils.py`
extracts them from the template):

1. Vocabulary
2. Story (whole week visible)
3. Warmup and Grammar
4. Grammar to Spanish
5. Examples and Translation Practice
6. Student Questions
7. Self-review of the assembled week

`state.py` holds each day's finished sections and assembles the final
Markdown in a fixed order. Small, single-purpose calls follow the rules
better than one large call, and a failure costs one pass, not the run.
`sourcecode/README.md` has the detail of each pass.

## Reliability

| Mechanism | Setting (`config.py`) | Default |
|---|---|---|
| Connect timeout | `CONNECT_TIMEOUT` | 10 s |
| Inactivity timeout (no new data from Ollama) | `INACTIVITY_TIMEOUT` | 120 s |
| Retries after a retryable failure | `MAX_RETRIES` | 2, backing off 10 s then 30 s |
| Re-run a pass missing a day or section | `PASS_COVERAGE_RETRIES` | 1 |
| Warn when a call fills the context window | `CONTEXT_WARN_RATIO` | 85% |
| Self-review result accepted only if length stays within | `SELF_REVIEW_MIN/MAX_LENGTH_RATIO` | 0.70 to 1.50 |

The inactivity timeout counts silence, not total time, so a long steady
generation never trips it. It includes the wait for the first token.

If a call reaches 100% of `num_ctx`, Ollama stops with
`done_reason=length` and the output is cut off. The run summary has a
"context" column; act on any warning before trusting that week.

## Checkpoints and resume

Every run writes a folder, `runs/<id>_<KIND>_<time>/`, with `run.log`,
a checkpoint after each finished step and the debug prompts and
responses. If a run stops, run the same command again with `--resume`.
It skips finished steps. It refuses to resume if the inputs changed
since the run began (a hash is stored). `runs/` can be deleted at any
time.

## Exit codes

| Code | Meaning | What to do |
|---|---|---|
| 0 | success | |
| 1 | input problem: bad arguments, missing file, broken storyboard or template | fix the input and rerun |
| 2 | Ollama problem: cannot connect, model missing, timeout, bad response | fix the server or network, then `--resume` |
| 3 | lesson written but failed structural validation (a missing day or section) | read the summary; fix by hand or rerun |
| 4 | unexpected internal error | details are in `run.log` |
| 130 | interrupted with Ctrl-C | `--resume` |

## Testing without a model

`tools/mock_ollama.py` is a fake Ollama server that returns well-formed
but meaningless lessons. Choose a failure with `--mode` (for example
`failat:N` to fail from call N on and test resume; the script's header
lists the others, such as `flaky`, `hang`, `empty` and `dropday`). Together with the 90 unit tests (`python3 -m unittest
discover -s tests -t .` from `sourcecode/`) it checks the plumbing in
seconds. It says nothing about lesson quality; only a real model does.
