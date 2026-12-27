# Zen Song Wrapper

Portable wrapper for zen's perfected songs. Give this repo to any AI and it should produce songs the zen way: same lyric, same style prompt, same rules, same checks.

**Honest limit:** no repo can guarantee identical audio from another AI/generator — generation is stochastic and the model matters (Mozart Hans 2.0 vs Hans 1.0 is the proven example). This wrapper guarantees identical *instructions*. Zen's ear is the final judge.

## How to use with another AI
1. Paste `BOOTSTRAP-PROMPT.txt` as the first message, and give the AI this repo (link, zip, or paste the files).
2. Tell it which recipe: e.g. "Use recipes/provider-perfect-pair.md, make it on Mozart Hans 2.0."
3. If the AI cannot open the repo, paste `AGENTS.md` + the one recipe file instead. That is enough.

## Contents
- `AGENTS.md` — the wrapper core: rules any AI must follow.
- `SKILL.md` — same wrapper in skill format for AIs that load skills.
- `BOOTSTRAP-PROMPT.txt` — single copy-paste block to start another AI.
- `recipes/` — only the perfected/kept anchors, not every attempt:
  - `provider-perfect-pair.md` — "It's perfect" pair, Hans 2.0 (style prompt labelled reconstruction; exact prompt was not saved)
  - `provider-v3-sample.md` — kept sample, kid-voice staging lesson
  - `letting-go-slowly-metal1.md` — preferred chorus-throw dynamics, measured
  - `letting-go-slowly-metalnew.md` — latest anchor lyric + prompt
  - `nuraisah-sarang-punk-queen-3.md` — "more like this", exactly 140 BPM
  - `nuraisah-chant-parade-frozen-lyric.md` — frozen lyric, style may change
  - `nuraisah-sarangbit.md` — K-pop reference; Yeongwonhi vocal correct, don't change

## Updating
When zen calls a new take perfect / keep / more-like-this, add its recipe here with exact lyric + style prompt, generator, model, measured tempo/duration, and label exact vs reconstruction. Remove nothing zen hasn't told you to remove.
