# ZapGPT: language to biological intervention

University of Vermont and Tufts University, 2024 to present · **Role: project lead** (designed the system, built the
pipelines, trained and evaluated the models, wrote the paper) · with Douglas Blackiston, Michael Levin and Josh Bongard

[← back to all projects](../README.md)

## The problem

A biologist knows what they want a tissue to do ("make it grow a second head", "make the cells move together") but not
which drug, dose or stimulus will do it. ZapGPT is a family of language-model agents that take that goal in plain
English and return an intervention, learned offline from an archive of past experiments rather than from new lab time.

## What I built

- **Prompt-to-intervention models** for living xenobots, simulated tissue and evolved robots, trained offline on
  archives of past experiments.
- **Simulator-in-the-loop pipelines.** The agent proposes, a tissue or physics simulator tests, and the outcome feeds
  the next round.
- **A vision-language judge** that scores behaviour from video, validated against measured behaviour.
- **Evaluation discipline.** Held-out tests, versioned data and checkpoints, and audits of the data that caught an
  optimizer exploiting a simulator loophole.

## Output

- *Toward Controlling Biology with Language: Offline Learning of Prompt-Conditioned Interventions for Cells, Organoids,
  and Biobots.* N. H. Le, D. Blackiston, M. Levin, J. Bongard. [arXiv:2610.02247](https://arxiv.org/abs/2610.02247),
  under review at ICLR 2027.
- *Giving Simulated Cells a Voice: Evolving Prompt-to-Intervention Models for Cellular Control.* GECCO Companion, ACM, 2025.
- Provisional patent, University of Vermont and Tufts University, filed 2026. Supported by the U.S. Army Research Office.

The core code and data are not public because of the patent filing.

## Sub-projects with public code

### [paint-by-words](https://github.com/drnamlabs-gif/paint-by-words): the same question on real cell images

Ask a public Cell Painting archive (Recursion's RxRx3-core: 56,700 compound wells, 1,671 compounds, 8 doses, six
fluorescent channels) for a phenotype in plain English; get a compound, a dose and the image evidence, or a refusal.

| on compounds with unseen scaffolds (5-seed AUC) | unseen phrasing | unseen combination |
| --- | --- | --- |
| **paint-by-words** | **.799** | **.861** |
| toxicity-only baseline (never reads the request) | .696 | .789 |
| dose-only baseline | .722 | .761 |

Refuses wishes that nothing in the archive satisfies with AUC .85. The main finding is in the paper's title, *Most of It
Was Toxicity*: on this kind of data a good-looking phenotype model is mostly a toxicity detector, so every answer is
reported next to the toxicity baseline.

### [CellBio-GPT](cellbio-gpt.md): a small language model trained against the tissue simulator

See its own page.
