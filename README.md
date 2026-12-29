# Jimmy Contrini pack

## Install

Needs a Mac (macOS 14 or newer) with [Homebrew](https://brew.sh), then `brew install node ffmpeg python`, and
[Claude Code](https://claude.com/claude-code) installed and signed in. Clone onto the Mac's own disk, not an external drive.

```bash
git clone https://github.com/croach22/content-connie.git && cd content-connie
```

```bash
git clone https://github.com/croach22/jimmy-contrini-pack.git packs/jimmy-contrini-pack
```

```bash
./setup.sh
```

```bash
./start.sh
```

Open http://127.0.0.1:4800. `./setup.sh` installs the Connie skills into Claude Code and adds this pack to the app.
Then, in a Claude Code session: "here's the film day" with the footage folder and the script doc.

To update: `git pull` in `content-connie` and in `packs/jimmy-contrini-pack`, then `./setup.sh` again.

Preferences on Connie's shared tools; each file in `look/` changes only what differs from the tools' defaults. Run each step with `--pack <path to this folder>` (a full path).

- `look/pauses.json`: after the cut, `pauses.py` closes pauses over 0.45 s to 0.14 s after / 0.10 s before the voice,
  breaths included (a breath cut sits at its quietest point with a 30 ms fade).
- `look/compile.json`: cuts on the voice with 0.10 s before and 0.14 s after (`cut: pads`), lines under 0.45 s apart
  play on as one cut, longer pauses close; holds 1 s after the last word;
  exports at 11 Mb/s.
- `look/reframe.json`: fixed crops, wide and tight in turn by paper-edit section.
- `look/captions.json`: white Inter word by word at two thirds down; lime accent words and one lime punchline block.
- `look/cues.json`: the title (its bottom edge stays above his cap; a line too long for the width is set smaller), the scrambling name card on the second section, Jimmy's sounds, the music bed
  (dips 4 dB under the thud).
- `sounds/`: the music bed and the name-card, pluck, inhale and thud effects.

## Making videos from a film day

The flow is the shared batch skill's (`connie-batch`): plan in chat, his approval, one build agent per script, review
in the editor. This pack's `look/workflow.json` makes a film day one many-video project, finished as one batch.
What is Jimmy's:

- **His script doc.** A Google Doc per film day ("Film Session Prompts <date>", Short-Form Prompts tab), copied to the
  footage's `edit/` as `scripts-<date>.md`: one `##` per script with its title, an **On-screen text hook** line, then
  the script as one paragraph. He ad-libs, so a script is matched by its talking points, not word for word.
- **Takes.** Each script is read in a few takes, often restarting mid-line; the last full take is usually the cleanest.
  A script he skipped or never finished is named as missing in the plan.
- **The cut.** The script's lines in script order, the best take of each, one `##` section per beat (the sections
  alternate wide and tight). Pacing is `look/compile.json` and `look/pauses.json`. He speaks fast: about 3.4 words a
  second once pauses close (499 words in 2:25.8), so a plan's rough length is words ÷ 3.4. Videos run 1–2:30.
- **Captions plan** (`edit/<script>.caption-plan.json`): `accent` words (one every few sentences, on the word that
  carries the point), at most one `big` punchline, and bracketed words shown as spelled there (`"[They were a maker]"`).
  White or cream shirt: the planner writes `edit/look/<video>/captions.json` = `{"flow": {"lightShirt": true}}` for
  that video (the pack default is a dark shirt); captions then get a heavier dark edge. The title needs no setting.
- **Look checks, every video** (one frame per clip): light or dark shirt, as above. The title places itself; if graphics
  prints `WARNING: the title stays on through a framing change`, end the title earlier with `until`.
- **Names:** terms he says in many videos (linktw.in, Leila, Julian Dorey) live in `glossary.json`; captions join
  Whisper's split compounds ("hard-working") and keep one names file per video (`look/captions.json`).
- **Graphics plan** (`edit/<script>.graphics-plan.json`): the title is the script's on-screen hook in capitals, 2–3
  lines split by `/`; sounds are `inhale` + `thud` on the punchline and `pluck` on a list beat.
