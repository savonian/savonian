# Antti Savolainen

I work on applied machine learning in Python and PyTorch, with a focus on 3D computer vision. I’m looking for AI/ML engineering roles where I can build models and evaluate how well they transfer to new data.

## Matching 3D scans across imaging modalities

For my master’s thesis at Aalto University, I built a retrieval system that takes a CT or cone-beam CT scan and searches for the same patient in the other modality. I implemented the preprocessing, training, inference, and evaluation pipeline for Siamese networks with 3D encoders.

The hardest part was the shift between datasets. On a held-out post-mortem dataset, the model trained on public data ranked the correct match first in **37.6%** of cases. With domain-specific fine-tuning and augmentation, that rose to **76.2%** on the same holdout. [Read the thesis at Aalto University](https://aaltodoc.aalto.fi/handle/123456789/149534)

## Industrial machine learning

At Wärtsilä R&D, I co-developed a 3D residual U-Net for segmenting material inclusions in ultrasonic scans. I worked on synthetic training data and trained models on the LUMI supercomputer. I also built a BERT-based application for organizing engineering simulation reports.

## Kentälle · A live system you can try

I play competitive tennis. Finding a court in Uusimaa used to mean checking several club calendars. Kentälle brings **nine venues across three booking systems** into one search, with a direct handoff to each club.

I built the TypeScript adapters for JSON and HTML calendars and deployed the Next.js app on Vercel in Stockholm. GitHub Actions builds the app and runs unit tests and mobile and desktop browser tests. One regression test covers a real outage where a provider kept publishing available times but stopped returning court names.

**[Try Kentälle](https://uusimaa-tennis.vercel.app/)** · [Explore the source](https://github.com/savonian/uusimaa-tennis) · [See the CI runs](https://github.com/savonian/uusimaa-tennis/actions/workflows/checks.yml)

<details>
<summary>See the court finder</summary>

<img src="https://raw.githubusercontent.com/savonian/uusimaa-tennis/main/docs/images/finder-desktop.png" width="750" alt="Kentälle comparing available one-hour tennis courts at Grani Tennis and Rosegarden.">

</details>
