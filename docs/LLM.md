# The language model

## What the pipeline uses

`pipeline-qwen38:latest`: an Ollama model built over the open-weight
`qwen3.8:27b-mlx` (about 18 GB) with `pipeline-qwen38.modelfile`. The
name is set in one place, `MODEL_NAME` in `sourcecode/config.py`.

The Modelfile sets the sampling parameters that the per-call `options`
do not override (`top_k` 20, `top_p` 0.9, `min_p` 0, `repeat_penalty` 1)
plus `temperature` 0.5 and `num_ctx` 65,536. Its `SYSTEM` prompt is
mechanical: follow the prompt, output only what is asked, add nothing.

**No persona on purpose.** If you keep a chat model on the same base
weights, keep it as a separate tag. A persona or tool preferences in the
pipeline model compete with the template rules, and the templates should
be the only instructions the model sees.

**Thinking is left on.** The model reasons before it answers, and those
tokens count against `num_ctx`. Turning thinking off through the API made
the model stop after one day in testing, so `think` is not set. If you
change this, test a whole week.

## The model license

The MIT license of this repository covers the code, templates, storyboard
and example lessons. It does not cover the model weights, which carry
their publisher's license. Download them yourself with `ollama pull`.

## What the model is good and bad at

Good: following a long, structured template when the work is cut into
small passes; keeping a story's facts consistent across a week; writing
simple, short English sentences.

Needs a teacher's read:

- Spanish. Typical misses: English titles (Mr.) inside Spanish
  sentences, wrong gender on acronyms, the answer repeated inside a hint,
  and literal translations of idioms. Known, recurring corrections go in
  `BASE_CORRECTIONS` (`commonFunctions.py`) or the template's
  `REGIONAL_REGISTER` block, so they are fixed in code instead of by
  hand each week.
- Rules enforced only by prompt: sentence length, comma limits and
  connector choice in the Five-Minute Mini Story. See "Known gaps" in
  `sourcecode/README.md`.
- Level drift: lessons can come out harder than the target level.

The author's observation, not a benchmark: a hosted model with the same
name often does better than the same model quantized to run locally.
Local models are the backup here, so lessons can still be made without
internet.

## Swapping the model

1. Pick a model that fits your memory (`HARDWARE.md`) and has a context
   window of at least 64k tokens.
2. Change `FROM` in the Modelfile; rebuild with `ollama create`.
3. Change `MODEL_NAME` in `config.py` if you changed the tag.
4. Run `python3 pipeline.py ... --check`, then a full week.
5. Read the run summary's context column and the `WARNING` lines.
6. Compare the lesson with the previous model's on the same storyboard
   before trusting it with a new week.

## Using something other than Ollama

Everything goes through `ollama_client.generate()`. A replacement must
accept a prompt and a model name, stream text, report why generation
stopped (so a truncated answer is not taken as a finished one), and
expose a way to check the server and model before a run. Keep the typed
errors in `errors.py` so exit codes and resume still work.
