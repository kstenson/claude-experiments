# The Lab — Claude Experiments

A collection of ongoing experiments built with Claude. Each project is
self-contained and publishes to GitHub Pages.

**Live site:** https://kstenson.github.io/claude-experiments/

## Projects

| Project | What it does | Path |
|---------|-------------|------|
| [AI-Infrastructure Basket](ai-infra-basket/) | A weekly-tracked, equal-weighted basket of 15 "picks & shovels" AI-infra stocks (no Nvidia) vs the S&P 500 — buy & hold, an actively traded book re-weighted every Friday, and the index. | `ai-infra-basket/` |
| [Self-Determination](self-determination/) | A new standalone generative art page every day — 142 so far. One classic algorithm each time (flow fields, fractals, fluids, n-body gravity, cellular automata, search, graph colouring, string search, palindromes, game trees, impartial games, matching, sampling, weighted random choice, shuffling, random tilings, streaming, majority voting, cardinality estimation, hashing, error correction, computational geometry, closest pairs, sweep lines, triangulation, secret sharing, line simplification, spatial indexes, cycle detection, curves, corner cutting, line rasterization, sphere tracing, polygon clipping, point-in-polygon tests, network flow, spanning trees, loop-erased random walks, assignment, Eulerian paths, topological sorting, strongly connected components, Gray codes, dynamic programming, content-aware resizing, exact cover, clustering, perceptrons, sequence decoding, number theory, shift-and-add trigonometry, fast multiplication, shift registers, sorting, sorting networks, heaps and priority queues, interval scheduling, longest increasing subsequences, graph ranking, shortest paths and negative cycles, derivative-free optimization, linear programming, logical clocks, expression parsing, regular expression matching, diffing, randomized data structures, cache replacement, garbage collection, motion planning, colour quantization, distance transforms, ear clipping, multi-armed bandits, circle packing, persistent homology, inverse kinematics, numerical integration, compression and signal processing), interactive and dependency-free, each with a short note on why it's worth knowing. The [gallery](self-determination/) lists them all. | `self-determination/` |
| [World Mood Score](world-mode-score/) | Daily AI-generated global mood dashboard. Scores the day 0–100 across five dimensions and seven regions, citing every source. | `world-mode-score/` |
| [Song Bird](song-bird/) | Each day's World Mood Score becomes a song — lyrics and music composed to match the tone, synthesized live in the browser with Strudel. | `song-bird/` |
| [Daily Divide](daily-divide/) | One contested political issue a day, scored on the facts. A left–right meter weighs each side's checkable claims and reasoning, sets the values disagreements aside, and names the bias clouding the debate. | `daily-divide/` |
| [UK Politics Fact-Check League](factcheck-league/) | The most-discussed claim in UK politics each day, fact-checked against primary sources and scored 0–100 on a truth meter, with a running cross-party league table of everyone featured. | `factcheck-league/` |
| [Podcast Digest](podcast-digest/) | A weekly episode built from my podcast subscriptions: Claude summarises every new episode, gives a listen/skip verdict, and splices the best clips in the hosts' own voices between narrated links — published as its own podcast feed with chapters. | `podcast-digest/` |

## How it's organized

```
index.html                     ← the lab hub (links to all projects)
self-determination/            ← daily generative art experiments
  index.html                   ← experiment gallery
  experiments/YYYY-MM-DD/      ← one folder per day
  experiments/_template/       ← scaffold for new experiments
  EXPERIMENT_PLAYBOOK.md       ← instructions for adding experiments
  scripts/validate.mjs         ← experiment validator
world-mode-score/              ← daily mood dashboard
song-bird/                     ← daily generative music
daily-divide/                  ← daily political fact meter
factcheck-league/              ← daily UK claim fact-check + league table
  index.html                   ← truth meter + league (renders from JSON)
  data/entries.json            ← one entry per day; league computed client-side
  PROMPT.md                    ← the daily fact-check workflow
  validate.mjs                 ← data linter
podcast-digest/                ← weekly podcast digest (Python + ffmpeg + Claude)
  digest/                      ← pipeline: feeds, transcripts, writer, tts, audio, publish
  config.toml                  ← show settings; subscriptions.opml lists the feeds
  feed.xml                     ← the digest's own podcast feed
shared/                        ← common building blocks used across experiments
  history-nav.js / .css        ← the "browse past days" navigator
```

Each project has its own README with details on how it works and how
its daily routine runs.

## Browsing history

Every daily experiment shares one **history navigator** (`shared/history-nav.js`)
so you can step through past days the same way everywhere: ◀ older / a date
picker / newer ▶, a **Latest** button, and a shareable `#YYYY-MM-DD` link. See
[`shared/README.md`](shared/README.md).
