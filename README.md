## Nam H. Le, Ph.D.

Applied machine-learning researcher, postdoctoral fellow at the University of Vermont (with Josh Bongard and Michael Levin).
I build machine learning that has to work on real data: language and vision-language models trained and fine-tuned
end to end, evolutionary and genetic-programming search for trading signals (alphas) in quantitative trading, and AI
for science on cell images, living tissue and robots. I report a trivial baseline next to every result, because the
baseline is often what the model learned.

**Areas:** machine learning · LLMs and VLMs · alpha search and quant trading · AI for science · evolutionary search

**Website:** [drnamlabs.com](https://drnamlabs.com) · **Publications:** [drnamlabs.com/publications](https://drnamlabs.com/publications) · **ORCID:** [0000-0002-6862-9257](https://orcid.org/0000-0002-6862-9257)

### Selected projects

| Project | What it does | Result |
| --- | --- | --- |
| [paint-by-words](https://github.com/drnamlabs-gif/paint-by-words) | Ask a public Cell Painting archive (RxRx3-core, 222,601 wells) for a phenotype in plain English; get a compound, a dose and the evidence. | A request-blind toxicity baseline scored 0.833 against the model's 0.842. Rebuilding the task around that control raised the margin about tenfold. |
| [cellbio-gpt](https://github.com/drnamlabs-gif/cellbio-gpt) | A 40.5M-parameter language model built from scratch: tokenizer, pretraining on 3.2M PubMed abstracts, SFT, DPO, then GRPO with a tissue simulator as the reward. | 0.772 on an exam sealed before training, against 0.602 for a hosted frontier model used zero-shot. |
| [gpt-morph](https://github.com/drnamlabs-gif/gpt-morph) | A LoRA-tuned 1.5B model compiles a text description into a robot body; evolution finds body and gait in MuJoCo. A tuned 3B VLM names the behaviour from frames. | VLM: 87% on unseen bodies against 2% for the base model. Pre-written physics tests caught six simulator exploits. |
| [devoformer](https://github.com/drnamlabs-gif/devoformer) | Symbolic regression with a grammar as the genome and a pretrained transformer as development. | Code, weights, results and technical report. |

### Code for papers

- **Model collapse as Rogers' paradox** ([rogers-model-collapse](https://github.com/drnamlabs-gif/rogers-model-collapse)). Lineages of language models trained on their own output; a transmission chain with no free parameter predicts rare-knowledge loss. arXiv:2611.06022.
- **Self-referential attention** ([self-referential-attention](https://github.com/drnamlabs-gif/self-referential-attention)). Modern Hopfield networks and real BERT attention heads that rewrite their own memories drift to the average.
- **Relocating nonlinearity** ([relocating-nonlinearity-data](https://github.com/drnamlabs-gif/relocating-nonlinearity-data)). How a downstream learner changes what genetic programming has to evolve. arXiv:2610.09347.
- More: [forces-at-hand](https://github.com/drnamlabs-gif/forces-at-hand) · [two-laws](https://github.com/drnamlabs-gif/two-laws) · [phenotype-first-evolution](https://github.com/drnamlabs-gif/phenotype-first-evolution) · [oddworld](https://github.com/drnamlabs-gif/oddworld) · [vitanova](https://github.com/drnamlabs-gif/vitanova)

### Also built

[BunnyQuant](https://bunnyquant.com), a market-analytics and trading platform with live data pipelines (crypto, CME futures, US and Vietnamese equities), probabilistic volatility, tail-risk and regime models, and native iPhone apps ([bunnyquant-ios](https://github.com/drnamlabs-gif/bunnyquant-ios)), run in production for paying subscribers. I trade its models live and publish every fill at [bunnyquant.com/journal](https://bunnyquant.com/journal).

**Stack:** Python, PyTorch, Hugging Face, LoRA, DPO/GRPO, MuJoCo, scikit-learn, SLURM/HPC, Swift.
