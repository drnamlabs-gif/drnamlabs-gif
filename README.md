## Nam H. Le, Ph.D.

Applied machine-learning researcher and engineer. Postdoctoral fellow at the University of Vermont (with Josh Bongard
and Michael Levin), and founder of [BunnyQuant](https://bunnyquant.com). I lead projects end to end: frame the problem,
build the data pipeline, train the model, evaluate it against a baseline that never sees the question, and ship it.

**Areas:** LLMs and VLMs · time series and quant trading · AI for science · evolutionary search

**Website:** [drnamlabs.com](https://drnamlabs.com) · **Publications:** [drnamlabs.com/publications](https://drnamlabs.com/publications) · **ORCID:** [0000-0002-6862-9257](https://orcid.org/0000-0002-6862-9257)

### Projects

Each project has its own page: my role, what I built, the result next to its baseline, and the code where it is public.

| Project | What it is | Code |
| --- | --- | --- |
| [**ZapGPT: language to biological intervention**](https://github.com/drnamlabs-gif/drnamlabs-gif/blob/main/projects/zapgpt.md) | Language-model agents that turn a plain-English goal into an intervention on cells, tissue and biobots. Lead; ICLR 2027 submission; provisional patent. | Protected (patent); public sub-project [paint-by-words](https://github.com/drnamlabs-gif/paint-by-words) |
| [**GPT-Morph: language to robots**](https://github.com/drnamlabs-gif/drnamlabs-gif/blob/main/projects/gpt-morph.md) | A LoRA-tuned 1.5B model compiles a sentence into a design spec; evolution finds body and gait together in MuJoCo; pre-written rules check the result. | [gpt-morph](https://github.com/drnamlabs-gif/gpt-morph) |
| [**CellBio-GPT: an LLM built from scratch**](https://github.com/drnamlabs-gif/drnamlabs-gif/blob/main/projects/cellbio-gpt.md) | 40.5M-parameter model, every stage written in PyTorch: tokenizer, pretraining, SFT, DPO, GRPO with a tissue simulator as the reward. | [cellbio-gpt](https://github.com/drnamlabs-gif/cellbio-gpt) |
| [**BunnyQuant: market analytics platform**](https://github.com/drnamlabs-gif/drnamlabs-gif/blob/main/projects/bunnyquant.md) | Founder, full stack. Live data pipelines, volatility, tail-risk and regime models, web app and native iPhone apps, run in production for paying subscribers. | [bunnyquant-ios](https://github.com/drnamlabs-gif/bunnyquant-ios) · [bunnyquantvn-ios](https://github.com/drnamlabs-gif/bunnyquantvn-ios) |
| [**LLMs trained on their own output**](https://github.com/drnamlabs-gif/drnamlabs-gif/blob/main/projects/llm-lineages.md) | Model collapse in lineages of language models, a parameter-free model that predicts it, and the theory of when post-training can work. | [rogers-model-collapse](https://github.com/drnamlabs-gif/rogers-model-collapse) · [self-referential-attention](https://github.com/drnamlabs-gif/self-referential-attention) |
| [**Machine discovery of laws**](https://github.com/drnamlabs-gif/drnamlabs-gif/blob/main/projects/law-discovery.md) | A transformer learns the grammar of a field at a date; a search ranks candidate laws by how short they are in it (finds Planck 1900). DevoFormer for symbolic regression. | [devoformer](https://github.com/drnamlabs-gif/devoformer) · [relocating-nonlinearity-data](https://github.com/drnamlabs-gif/relocating-nonlinearity-data) |
| [**Evolution and learning (research)**](https://github.com/drnamlabs-gif/drnamlabs-gif/blob/main/projects/evolution-and-learning.md) | Simulations of how evolution, individual learning and social learning interact. Ph.D. line and its follow-ups. | [forces-at-hand](https://github.com/drnamlabs-gif/forces-at-hand) · [two-laws](https://github.com/drnamlabs-gif/two-laws) · [more](https://github.com/drnamlabs-gif/drnamlabs-gif/blob/main/projects/evolution-and-learning.md) |

**Stack:** Python, PyTorch, Hugging Face, LoRA, SFT/DPO/GRPO, MuJoCo, scikit-learn, SQL, SLURM/HPC, Swift/SwiftUI.
