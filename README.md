# Antti Savolainen

I work on applied machine learning in Python and PyTorch, with a focus on 3D computer vision. I’m looking for AI/ML engineering roles where I can build models and evaluate how well they transfer to new data.

## Selected software

| Project | What you can inspect |
| --- | --- |
| [Kentälle](https://github.com/savonian/uusimaa-tennis) | A deployed tennis-court finder with adapters for three booking systems. |
| [TennisQuant](https://github.com/savonian/tennisquant-showcase) | A runnable modelling showcase with date-safe Elo replay and a documented market comparison. |
| [KARPAASI](https://github.com/savonian/karpaasi-showcase) | A native Android training log with on-strap recording, offline storage and an interactive synthetic workout. |
| [TennisQuant Data](https://github.com/savonian/tennisquant-data-showcase) | A curated data-validation example that preserves conflicting match results for review. |

## Matching 3D scans across imaging modalities

For my master’s thesis at Aalto University, I built a retrieval system that takes a CT or cone-beam CT scan and searches for the same patient in the other modality. I implemented the preprocessing, training, inference, and evaluation pipeline for Siamese networks with 3D encoders.

The hardest part was the shift between datasets. On a held-out post-mortem dataset, the model trained on public data ranked the correct match first in **37.6%** of cases. With domain-specific fine-tuning and augmentation, that rose to **76.2%** on the same holdout. [Read the thesis at Aalto University](https://aaltodoc.aalto.fi/handle/123456789/149534)

## Industrial machine learning

At Wärtsilä R&D, I co-developed a 3D residual U-Net for segmenting material inclusions in ultrasonic scans. I worked on synthetic training data and trained models on the LUMI supercomputer. I also built a BERT-based application for organizing engineering simulation reports.

## Evaluating tennis win probabilities with TennisQuant

I built a Python and React research terminal for comparing tennis players across surfaces. With results dated only to the day, two matches played on Tuesday could leak information into each other. I took player ratings from the end of Monday for both, and wrote a regression test that changes Tuesday’s winners to prove that day’s estimates stay fixed.

The original terminal covered **33,904 matches**. On 5,942 matches with paired closing odds in the 2025 development sample, calibrated XGBoost scored **0.6324 log loss** against **0.5898 for the market**. Lower is better. You can run the Elo replay and inspect the comparison yourself. Explore the [TennisQuant showcase](https://github.com/savonian/tennisquant-showcase) or read the [one-page case study](https://github.com/savonian/tennisquant-showcase/blob/main/docs/TennisQuant-case-study.pdf).

<details>
<summary>See the terminal reconstruct Sinner vs. Alcaraz</summary>

<img src="https://raw.githubusercontent.com/savonian/tennisquant-showcase/main/docs/images/historical-match.png" width="750" alt="The terminal reconstructs the 2025 Turin matchup, assigning Sinner a 65.9% win probability and showing the recorded result separately.">

Historical reconstruction derived from filtered match data. [Valuebetennis, Tennis results and odds since 2021](https://www.valuebetennis.com/en/donnees.htm) ([CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)).

</details>

**TennisQuant Data.** I also built the collector’s result-validation rules. The runnable example catches two IDs that describe the same match at the same instant but name opposite winners. It preserves both claims for review before either can affect the ratings. [Run the data engineering example](https://github.com/savonian/tennisquant-data-showcase)

## Kentälle tennis court finder

I play competitive tennis. Finding a court in Uusimaa used to mean checking several club calendars. Kentälle brings **nine venues across three booking systems** into one search, with a direct handoff to each club.

I built the TypeScript adapters for JSON and HTML calendars and deployed the Next.js app on Vercel in Stockholm. GitHub Actions builds the app and runs unit tests and mobile and desktop browser tests. One regression test covers a real outage where a provider kept publishing available times but stopped returning court names.

**[Try Kentälle](https://uusimaa-tennis.vercel.app/)** or explore the [source code](https://github.com/savonian/uusimaa-tennis) and [CI runs](https://github.com/savonian/uusimaa-tennis/actions/workflows/checks.yml).

<details>
<summary>See the court finder</summary>

<img src="https://raw.githubusercontent.com/savonian/uusimaa-tennis/main/docs/images/finder-desktop.png" width="750" alt="Kentälle comparing available one-hour tennis courts at Grani Tennis and Rosegarden.">

</details>

## KARPAASI Android training log

I wanted to record cycling with my phone and play tennis without carrying it onto the court. I defined those workflows and used AI coding assistance to build and test an Android app around the Polar H10. It journals live heart rate and RR intervals, imports workouts stored on the strap and shows exactly where a reading is missing. The public edition includes the recorder and a synthetic session you can explore without hardware. [Explore the implementation](https://github.com/savonian/karpaasi-showcase) or [watch the short Android demo](https://github.com/savonian/karpaasi-showcase/releases/latest/download/KARPAASI-demo.mp4).
