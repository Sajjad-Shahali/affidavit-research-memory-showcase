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
  <sub>Click the animation for the full video (MP4). All names and numbers in it are invented demo data.</sub>
</p>

---

## The idea

Coding agents write hundreds of reports. Weeks later, one of them is asked "what was the accuracy?" and answers
with a number that sounds sure, and might be made up.

**Affidavit makes the agent show its source.** Every number comes back with the file and line that states it.
A claim that matches nothing is called out instead of repeated as fact.

| You ask | You get |
|---|---|
| "Is retriever-A accuracy 0.71?" | **SUPPORTED**, with the line it came from |
| "Is it 0.90?" | **CONTRADICTED**, with what the report really says |
| "What about retriever-C?" | **NOT_FOUND**: no evidence, which is different from "never happened" |
| "Is it still 0.71?" | The old value is **superseded** by the newer report |

## See it

- **Story page:** <https://sajjad-shahali.github.io/affidavit-research-memory-showcase/> (scroll through it)
- **Video:** [`media/affidavit-demo.mp4`](media/affidavit-demo.mp4), about a minute and a half, no sound
- **Offline:** open [`index.html`](index.html) in any browser

## Status

| | |
|---|---|
| Stage | Private beta, advisory only: the source report is always the authority |
| Accuracy | How often it misses or misreads results on real reports has **not been measured** |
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
