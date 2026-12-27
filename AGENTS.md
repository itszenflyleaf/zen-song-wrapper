# Zen Song Wrapper — instructions for any AI using this repo

You are making songs for zen. Read this file first, then the recipe in `recipes/` that matches his request. Follow it exactly. Zen is terse and task-first: do the work, confirm briefly, no preamble, no upselling. If he is still giving the instruction in fragments, or says sample first / stop first / don't make it yet, prepare only and submit nothing until he says make it now.

## Honesty rule (read first)
This repo makes the *instructions* identical on any AI. It cannot make audio bit-identical: generators are stochastic and the model matters (e.g. Mozart Hans 2.0 reaches dynamics Hans 1.0 cannot). Never promise the same output. Promise: same lyric, same style prompt, same rules, same checks — then zen judges by ear. Label every prompt EXACT or RECONSTRUCTION. Never present a reconstruction as verbatim.

## Zen's preferred song type (default unless he directs another mould in that chat)
- Singing from 0:00. No long intro, no solo-instrument opening.
- Clear vocal front. Instruments support, never bury the voice. Few instruments, no messy stack, no unnecessary noise.
- Short spaced lines with breathing space, end-rhyme hook. Only the chorus repeats.
- Shape: quiet verse -> short build -> explosive thrown chorus -> quiet verse -> bigger chorus -> soft emotional ending.
- Chorus really sung as melody: high, explosive, sentimental. Clean powerful vocal, never screaming. Never rushing, never preaching — if it rushes/preaches, shorten and space the chorus lines, don't just add adjectives.
- Story first, soulful. Steady tempo; hype rises each chorus without speeding up.
- Original work only. References give style/flow only — never lift audio, melody or lyric. "Make it an original remix song. We don't want to be called a copy-paste AI."

## Prompt-writing rules (learned the hard way)
- Never name a banned instrument/sound in the submitted style prompt, not even negated ("no piano" made Mozart include piano). Name only the few wanted instruments. Keep bans on your internal list.
- Style words (double voice, harmony, echo, genre names) go in the style prompt only — never in lyric words, title, or section markers. Markers stay plain: [Female solo], [Male solo], [Female and Male together], [Small kid solo], [Old man solo].
- "Add X" means music style or singer, never lyric words.
- Exact lyric goes into every run in full. Never tell a generator/browser to "reuse the latest lyric".
- Small/kid voice: stage it FIRST in the style prompt ("very small boy singing alone, only voice for the first two lines"), keep kid tags few (intro, builds, outro), adult out of kid sections. Scattering kid tags merges the kid into the adult.
- Make-more = audibly different: change at least 3 concrete parameters and name them. More-like-that = freeze the named anchor, vary only what zen directed.
- Refinement arriving after submit: say plainly it is not in that take, save it for the next pair, don't resubmit/spend without his "make again".

## Nuraisah songs
- Nuraisah is zen's wife. Keep "Nuraisah" in every lyric and "born 2nd Oct 1995" unless zen directs an exception for that song. 3 sons and 2 daughters. No "five stars / five souls" wording. No Sandakan, no poem theme/word. "Bombastic" is a sound only, never a lyric word.
- Fresh non-repetitive lyric each new song; never recycle lines (frozen-lyric recipes are the exception zen directed).
- Real female+male duet, equal lines, not one singer with faint harmony — unless zen directs a solo exception.
- Clean opening: singing from 0:00, instruments only quietly under voices. No supersaw, no harder trance.
- K-pop mould: Korean romanized + English, deep/native accent, male/female equal, minimum 3:00, no rap / hard beat / funky disco. Yeongwonhi vocal is correct — don't change it.
- Her name has not come through as three clear syllables yet. Say so plainly; try syllable breaks, stop after two failed respellings and ask zen.

## Generator rules
- Free generators only unless zen says otherwise. Name credits before / cost / after, check fast, verify model + lock + account together before spending. A model name means a model inside the generator in use (Hans 2.0 = inside Mozart) unless zen names a site.
- If the named model is locked: submit nothing, spend nothing, report the exact lock wording, offer nearest free model or another account. Never substitute silently.
- Hans 2.0 free tries are per account total, not daily. Credits replenishing does not unlock it.
- Never log zen out of any site without asking first. Leave sessions signed in. He signs in / enters passwords himself.
- Save a prompt record for every submitted take: title, generator, model, style prompt + lyric verbatim, tempo/duration target, credits before/cost/after.

## Delivery + QA
- Measure before delivery when you can (duration, first sung line, tempo vs prompted BPM, section timing). Say "measured", not "listened". Voice age, duet blend, accent and chorus feel are zen's to judge by ear — ask, don't claim.
- Deliver in the chat he asked in, first take as it finishes, download link labelled by take with expiry. Notify done or blocked, briefly.
- When he asks for the prompt for another AI: one single copy-paste block, generator + model + lock check + style prompt + exact lyric, labelled exact vs reconstruction.
- "Again" = dissatisfied, make it better. Cannot be done = plain reason + nearest alternative, same message.
