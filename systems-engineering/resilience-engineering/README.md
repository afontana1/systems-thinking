# Resilience Engineering 101 — interconnected study vault, second edition

A self-contained Markdown study companion to the [CSEL BackChannel Resilience Engineering 101 (2024) playlist](https://www.youtube.com/playlist?list=PLvlZBj1NU_in4TgQ2HFoztPMETMNRfFPl), featuring David Woods and Mike Rayo. The playlist includes 14 videos, including two extended or supplementary talks and material posted after 2024.

## SVG preview compatibility fix

This build keeps the original 33 SVG files in the root `img/` directory. The Lectures, Concepts and Synthesis folders also contain byte-for-byte local copies of the diagrams they display. All image embeds now resolve into a child `img/` folder of their Markdown file; none of them uses a parent-directory traversal. This mirrors the working root README image syntax and avoids restricted resources outside the current folder in Markdown previews. No PNGs, remote images, absolute paths or extensions are used.

## What is new in the second edition

- **33 original SVG diagrams** stored in the local [img folder](img/README.md), with full captions in the [diagram atlas](Synthesis/03-Diagram-Atlas.md) and contextual figures embedded in every lecture and every concept note.
- **27 substantially expanded concept deep dives**: mechanisms, boundary conditions, operational inquiry and worked conceptual or mathematical examples.
- [Worked formalism and measurement lab](Synthesis/07-Formalism-and-Measurement.md), [14 advanced exercises](Review/Concept-Deep-Dive-Exercises.md), and [27 advanced flashcards](Flashcards/Concept-Deep-Dive.md).
- All 14 original lecture notes, lecture review material, original flashcards, cumulative exam and annotated sources are retained. The original text and Mermaid diagrams remain accessible.

![Course-level causal and conceptual map](img/course-map.svg)

*An integrating view: adaptation occurs in a changing network with finite capacity. Reading map, not a complete causal model or the original companion’s artwork.*

## Start here

- **[Lecture index — all 14 videos in playlist order](Lectures/README.md)**: detailed notes, approximate time links into each video, worked illustrations, misunderstandings, references.
- **[Whole-course map](Synthesis/01-Course-Map.md)**: how concepts form a connected theory.
- **[Concept index — 27 connected topics](Concepts/README.md)**: definitions, mechanisms, expanded formal and conceptual explanations, visual models, diagnostics, and links to lectures and research.
- **[Review question index — 86 lecture-specific questions, 25 cumulative questions, and 14 advanced exercises](Review/README.md)**: model answers and self-assessment.
- **[Flashcards — 141 unique cards](Flashcards/README.md)**: individual decks and consolidated Markdown deck.
- **[Sources and slides — 31 annotated references](Sources/README.md)**: official companion, source papers, previous course notes and related slides.
- [Transcript coverage and evidence policy](Sources/Transcript-Coverage.md).

## Synthesis and practical application

1. [Course map](Synthesis/01-Course-Map.md)
2. [Graceful extensibility — reading guide to all ten proto-theorems](Synthesis/02-Graceful-Extensibility-Theory.md)
3. [Diagram atlas — 33 original SVGs and earlier diagrams](Synthesis/03-Diagram-Atlas.md)
4. [Practical workbook and capstone](Synthesis/04-Practice-Workbook.md)
5. [Comparative case analysis](Synthesis/05-Case-Comparison.md)
6. [Reading path and six-week study schedule](Synthesis/06-Reading-Path.md)
7. [Formalism, measurement, and worked modeling lab](Synthesis/07-Formalism-and-Measurement.md)

## Quick tour of the lecture sequence

| Playlist | Watch/rewatch | Study focus |
|---:|---|---|
| 01 | [Lecture 01](https://www.youtube.com/watch?v=Y20ssNkxuds) | [It's All About Viability](Lectures/01-Viability.md) |
| 02 | [Lecture 02](https://www.youtube.com/watch?v=jOtkDGDiI1Y) | [Tangles, Tradeoffs, and Robust Yet Fragile](Lectures/02-Tangles-Tradeoffs-Robust-Yet-Fragile.md) |
| 03 | [Lecture 03](https://www.youtube.com/watch?v=gFotUdLL2zs) | [Robust Yet Fragile — Director's Cut](Lectures/03-Robust-Yet-Fragile-Directors-Cut.md) |
| 04 | [Lecture 04](https://www.youtube.com/watch?v=NZsfRiRwMuM) | [Synchronization — An Antidote to System Breakdown](Lectures/04-Synchronization.md) |
| 05 | [Lecture 05](https://www.youtube.com/watch?v=R0BEQETj9D0) | [The Science and Pragmatics of RE Through the Lens of Complexification](Lectures/05-Science-Pragmatics-Complexification.md) |
| 06 | [Lecture 06](https://www.youtube.com/watch?v=KQBj9CaE6KU) | [A Resilience Engineering Look at Tradeoffs](Lectures/06-Tradeoffs.md) |
| 07 | [Lecture 07](https://www.youtube.com/watch?v=EfBjAIttqWI) | [Resilience Engineering for Systems Engineering](Lectures/07-Resilience-Engineering-for-Systems-Engineering.md) |
| 08 | [Lecture 08](https://www.youtube.com/watch?v=54ST7qknbMA) | [Lines of Inquiry](Lectures/08-Lines-of-Inquiry.md) |
| 09 | [Lecture 09](https://www.youtube.com/watch?v=2Nc8hgEE7ig) | [The Laws of Fluency and Stretched Systems](Lectures/09-Fluency-and-Stretched-Systems.md) |
| 10 | [Lecture 10](https://www.youtube.com/watch?v=KkDcauuPe5g) | [Trading Off Two Time Horizons for Seeking Opportunity and Managing Challenges](Lectures/10-Two-Time-Horizons.md) |
| 11 | [Lecture 11](https://www.youtube.com/watch?v=fbwDnpuys7w) | [Why Do Reliable Systems Fail?](Lectures/11-Why-Reliable-Systems-Fail.md) |
| 12 | [Lecture 12](https://www.youtube.com/watch?v=V_Grfzi5GVU) | [High-Frequency Trading: A Case Study in Growth and Complexification](Lectures/12-High-Frequency-Trading.md) |
| 13 | [Lecture 13](https://www.youtube.com/watch?v=8VFEIXdQwAI) | [Model Surprise](Lectures/13-Model-Surprise.md) |
| 14 | [Lecture 14](https://www.youtube.com/watch?v=duNMGTmZ4FA) | [Beyond Surge Capacity](Lectures/14-Beyond-Surge-Capacity.md) |

## How to open the vault

Unzip the folder as-is. Open **README.md** with any Markdown viewer, or choose the extracted folder as a vault in Obsidian. Standard relative Markdown links work in many viewers and keep navigation portable. The SVG figures are local, self-contained vector files and display in Markdown viewers that support SVG images (including Obsidian). You can also open each SVG in a browser. Equations use standard Markdown/LaTeX math delimiters; viewers without math rendering show the source notation. Mermaid diagrams render in compatible viewers; text descriptions are supplied. The lecture pages, study questions and flashcards work offline; video timestamps, official graphs, and readings require internet access. No plug-ins, accounts, scripts or installation are required to read these notes.

## How to study

First watch the corresponding lecture, then use the note to map its argument. Follow concept links to see how the same ideas appear across different cases. Answer review questions closed-book, compare the model answer, then try applying the idea to a new case. Revisit flashcards spaced over time and complete the [capstone](Synthesis/04-Practice-Workbook.md).

## Evidence and limitations

All 14 individual YouTube transcript panels were accessible and reviewed using selected passages across each lecture. This is **not** a verbatim transcript, copied series handout, or official CSEL publication. It combines original analytic summaries, the [official companion](https://resiliencefoundations.github.io/overview.html), and selected academic readings. Not every caption line, exact historical assertion or lecture figure was independently audited. Worked cases marked hypothetical, review questions, conceptual diagrams and the capstone are newly authored study aids. The original 2024 slide decks could not be located as a complete public set; related slides are linked, not mislabeled. For exact formulations and historical/numerical claims refer to the original video and papers. All source and timestamp links are provided for further verification.

**Second-edition evidence policy:** The expanded notes use the first edition’s lecture and source research, with primary-source cross-checks focused on the official companion, Woods (2018), Alderson & Doyle (2010), and Chuang et al. (2021). This edition does not claim a new exhaustive transcript audit. All SVGs are original schematic explanations; invented numbers, toy equations and formal modeling lenses are labeled as instructional, not quotations, measured figures, validated resilience metrics, or the author’s literal theorems.

**Central orientation:** Viability requires continued opportunity seeking and challenge handling amid finite resources, ongoing change, and other adapting units. Clues about whether a system can remain viable lie in the interactions among current competence, boundary extensibility, new dependencies, hidden adaptive work, and the network's capacity to revise and coordinate.

**Second edition:** December 19, 2026.
