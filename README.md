<p align="center">
  <img src="assets/logo.svg" alt="Affidavit logo" width="120">
</p>

<h1 align="center">Affidavit</h1>

<p align="center"><b>Every number cited. Every claim verified.</b><br>
<sub>A memory for coding agents that shows where each number came from.</sub></p>

<p align="center">
  <a href="https://sajjad-shahali.github.io/affidavit-research-memory-showcase/"><img alt="Story page: live" src="https://img.shields.io/badge/story%20page-live-e4ff3a?style=flat-square&labelColor=121110"></a>
  <img alt="Status: private beta" src="https://img.shields.io/badge/status-private%20beta-ff4a1c?style=flat-square">
  <img alt="Code: private" src="https://img.shields.io/badge/code-private-121110?style=flat-square">
  <img alt="Platform: Windows" src="https://img.shields.io/badge/platform-Windows-0078D6?style=flat-square&logo=windows&logoColor=white">
  <a href="LICENSE"><img alt="License: PolyForm Noncommercial 1.0.0" src="https://img.shields.io/badge/license-PolyForm%20Noncommercial-2430ff?style=flat-square"></a>
</p>

<p align="center">
  <a href="media/affidavit-demo.mp4"><img src="media/affidavit-demo.gif" alt="Animated walkthrough: from an agent's unsourced number to a cited, checked answer" width="760"></a>
  <br>
  <sub>Click the animation for the full video (MP4, 2 min 20 s: the story, then part 2 on how it was improved). All names and numbers in it are invented demo data.</sub>
</p>

<p align="center">
  <a href="#the-story">The story</a> ·
  <a href="#does-it-help">Does it help?</a> ·
  <a href="#see-it">See it</a> ·
  <a href="#status">Status</a> ·
  <a href="#contributing">Contributing</a> ·
  <a href="#license">License</a>
</p>

---

## The story

### 1. The problem

Coding agents write reports faster than anyone can read them: experiments, backtests, audits. A few weeks later
there are hundreds of files, and nobody remembers which one said what.

Then someone asks an agent, "what was the accuracy?" It answers at once, and it sounds sure. The number might come
from an old report. It might come from nowhere. In a chat window, a fact and a guess look exactly the same.

The usual fixes both hurt. Searching finds lines but not meaning. Making the agent read everything is slow and
expensive, and it still guesses when the answer is not there.

### 2. The idea

Treat every number like testimony: it must say where it came from.

Affidavit keeps a memory of your reports in which every number is stored together with the file, the line and the
exact words it was taken from. **No source, no answer.** The agent has to show its proof, and you can open the
line and check.

### 3. How it feels to use

1. **It reads your reports.** Your files are only read, never edited.
2. **It takes each number with its proof.** For example: "retriever-A accuracy 0.71, in this file, on line 7,
   quoted word for word".
3. **Nothing gets in without proof.** A value that a reader suggests must be found in the report, word for word.
   If it is not there, it is thrown away. If it is uncertain, it is set aside and never used as evidence.
4. **Then you just ask.** The agent checks before it speaks:

   | You ask | You get |
   |---|---|
   | "Is retriever-A accuracy 0.71?" | **SUPPORTED**, with the line it came from |
   | "Is it 0.90?" | **CONTRADICTED**, with what the report really says |
   | "What about retriever-C?" | **NOT_FOUND**: no evidence, which is different from "it never happened" |
   | "Is it still 0.71?" | The old value is **superseded** by the newer report |

   You can also ask for the best value, how something changed over time, which reports disagree, or which risks
   and decisions were written down. Each answer comes with its source.
5. **The story changes, and the memory follows.** When a newer report arrives, its value takes over and the old one
   stays in history, marked as superseded. If the newer report is deleted, the earlier value is current again.
6. **Disagreements are flagged, fairly.** Two reports that answer the same question under the same conditions but
   disagree are shown as a conflict for you to resolve. If the conditions differ, for example different fees,
   they are not compared, because that is not a disagreement.
7. **It keeps up by itself.** Drop a new report in your folder and nobody has to ask for it to be picked up.
8. **It stays yours.** Everything runs on your own computer, and nothing leaves it by default. A cloud model is only
   used if you switch one on, and then text is redacted first and a spending cap applies.

### 4. Does it help? <a id="does-it-help"></a>

A test on **invented** reports and 158 invented questions, with known answers:

| | Typical amount read per question | Answers right |
|---|---|---|
| Text search only | n/a | 78% |
| Grep | about 600 tokens | 86% |
| Read everything | about 6,500 tokens | 91% |
| **Affidavit** | **about 260 tokens** | **100%** |

In the same test, 50 of 50 claims were checked correctly and none was wrongly marked SUPPORTED.

**Read this with care.** The invented reports were written in the formats the tool reads, so these numbers are a
ceiling, not a forecast for your reports. How often it misses or misreads results on real reports has **not been
measured yet**.

#### Round 2: four more abilities, measured stage by stage

Four jobs were each started from a naive baseline, split into stages and improved one stage at a time, using ideas from the
research literature (retrieve-then-verify claim checking, cheap-first cascades, content-based matching of document versions).
Figures below are from the split with wording the system was never tuned on. The test reports are again **invented**.

| Job | Naive start | After the stages |
|---|---|---|
| Find decisions, risks and outcomes written in prose (F1) | 0.00 | 0.98 |
| Check a claim written in words (accuracy) | 0.69 | 0.93 with a local model; 0.86 with a cheaper cascade |
| Know which newer report replaces which (F1) | 0.53 | 1.00 |
| Flag real contradictions between reports (F1) | 0.39 | 0.86 |

Costs and limits: the model-based steps spend tokens and time; the cascade saves about 37% of both but misses reworded
evidence. One of my own test-data bugs made a stage look worse than it was until round 2 caught it. None of this has been
measured on real reports yet.

<p align="center">
  <a href="media/affidavit-round2.mp4"><img src="media/affidavit-round2.gif" alt="Animated bars: naive baseline against each improved stage" width="720"></a>
  <br><sub>Round 2 results video (51 s, no sound). Interactive version: <a href="https://sajjad-shahali.github.io/affidavit-research-memory-showcase/improvements.html">improvements page</a>.</sub>
</p>

### 5. Who it is for

People whose agents write piles of reports: machine-learning experiments, backtests, audits, or any folder of
Markdown reports they would like to be able to trust.

## See it

- **Story page:** <https://sajjad-shahali.github.io/affidavit-research-memory-showcase/> (scroll through it)
- **Video:** [`media/affidavit-demo.mp4`](media/affidavit-demo.mp4), 2 min 20 s, no sound: part 1 is the story, part 2 the staged improvements
- **Improvements page:** <https://sajjad-shahali.github.io/affidavit-research-memory-showcase/improvements.html> (switch split and round)
- **Round 2 video:** [`media/affidavit-round2.mp4`](media/affidavit-round2.mp4), 51 seconds, no sound
- **Offline:** open [`index.html`](index.html) in any browser

## Status

| | |
|---|---|
| Stage | Private beta, advisory only: the source report is always the authority |
| Accuracy | How often it misses or misreads results on real reports has **not been measured** |
| Agents | Shown working with Claude Code. Codex has not been demonstrated |
| Platform | Windows so far |
| Code | Not published. This repository holds only the story page |

## Contributing

The code is private, so there are no pull requests yet. I would still like to hear from you if you want to:

- give feedback on the story page or the idea,
- tell me what kind of reports you would want it to read,
- test it when a wider beta opens,
- talk about working together.

**To get in touch, [open an issue](../../issues/new)** with a short note about who you are and what you have in mind.
I will answer there.

## License

[PolyForm Noncommercial 1.0.0](LICENSE), unmodified from the
[official text](https://polyformproject.org/licenses/noncommercial/1.0.0). It applies to every file in this
repository: the page, the video, the animation and the logo. Personal and other noncommercial use is allowed, as the
license defines it; commercial use is not. For anything else, open an issue.

Copyright notice: [NOTICE](NOTICE). GitHub labels this license "Other" because it does not recognize PolyForm
licenses; the text in `LICENSE` is the one that counts.

The Affidavit tool itself is not part of this repository and is not licensed by it.

Third-party material: the page loads the fonts Anton, Archivo and IBM Plex Mono (SIL Open Font License 1.1) from
Google Fonts, and the badges above come from shields.io. Neither is distributed here.

<p align="center"><sub>Made by Sajjad Shahali Ramsheh</sub></p>
