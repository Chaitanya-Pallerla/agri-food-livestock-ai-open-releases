# Open AI releases in agriculture, food and livestock

A living list of research studies in **agriculture**, **food science** and **livestock and aquaculture** that apply AI
(large language models, vision-language models, agents, embodied and physical AI, robotics, computer vision, machine
learning and sixteen emerging technologies) **and publicly release their code, data or model weights**, with links.

**186 studies** with at least one open release · 121 checked by hand · 65 found automatically ·
last updated **2026-11-26** (updated automatically every 5 days).

| Domain | Studies | Code | Data | Model weights |
|---|---:|---:|---:|---:|
| [Agriculture](docs/agriculture.md) | 108 | 89 | 50 | 17 |
| [Food](docs/food.md) | 65 | 55 | 34 | 11 |
| [Livestock and aquaculture](docs/livestock-and-aquaculture.md) | 28 | 26 | 14 | 3 |

Browse: [by technology](docs/by-technology.md) · download as [CSV](data/studies.csv) or [JSON](data/studies.json)

**Technologies covered:** Machine learning and deep learning (71), Large language models (59), Computer vision (45), Robotics (22), Vision-language models (22), Foundation models (20), Retrieval-augmented generation and knowledge graphs (17), Hallucination detection (15), Protein language models (11), Quantization and edge deployment (9), Genomic language models (6), Reasoning models (6), Reinforcement fine-tuning (GRPO, RLHF) (5), Agents and agentic AI (3), Model Context Protocol and tool protocols (3), Distillation (3), Neuro-symbolic AI (2), Speech and voice assistants (1), Video generation (1)

## Latest additions

| Year | Study | First author | Technologies | Code | Data | Weights | Links | Status |
|---|---|---|---|:-:|:-:|:-:|---|---|
| 2026 | [Adaptive generalized regressive deep convolutional reinforcement learning for crop yield prediction in smart precision farming](https://doi.org/10.1038/s41598-026-66501-5) | Preethi Preethi | Machine learning and deep learning | ✅ |  |  | [GitHub](https://github.com/Raghudevdas/Crop) | auto |
| 2026 | [Interpretable Ensemble Learning for Multiclass Odor Prediction of Food Flavor Compounds: From Molecular Structure to Sensory Evaluation](https://doi.org/10.21203/rs.3.rs-11531512/v1) | Mingxia Zhao | Machine learning and deep learning | ✅ |  |  | [Zenodo](https://zenodo.org/records/22932520) | auto |
| 2026 | [Hybrid ensemble learning for precision reproductive and decision support in dairy cattle](https://doi.org/10.1038/s41598-026-79443-9) | Parham Khalifehzadeh | Machine learning and deep learning | ✅ | ✅ |  | [GitHub](https://github.com/Parham-4056/diary-estrus-prediction) ★1 | auto |
| 2026 | [A spatially explicit dataset of agriculture liming across the contiguous United States](https://doi.org/10.5194/essd-18-8801-2026) | Samuel Shou-En Tsao | Machine learning and deep learning |  | ✅ |  | [DOI](https://doi.org/10.5281/zenodo.15758274) | auto |
| 2026 | [SHAKTI: Evidence-Grounded Conversational AI for Nutrition and Health](https://doi.org/10.48550/arxiv.2611.29988) | Chaitanya Kumar Reddy Pallerla | Large language models, Retrieval-augmented generation and knowledge graphs, Hallucination detection | ✅ |  |  | [GitHub](https://github.com/Chaitanya-Pallerla/shakti-rag-nutrition) | auto |
| 2026 | [A multilingual vision-language retrieval-augmented assistant for smallholder farmer decision support](https://doi.org/10.1038/s41598-026-80633-8) | Yahya S. Alotibi | Retrieval-augmented generation and knowledge graphs, Hallucination detection | ✅ | ✅ |  | [dahlian00.github.io](https://dahlian00.github.io/AgroBenchPage/)<br>[GitHub](https://github.com/yalotibi/AgroVLM) | auto |
| 2026 | [AgriManager: A Framework and Benchmark for LLM-RL Generalization in Agricultural Management](https://doi.org/10.48550/arxiv.2611.28844) | Chi Gui | Large language models, Machine learning and deep learning | ✅ |  | ✅ | [GitHub](https://github.com/AgriManager-Framework/AgriManager)<br>[agrimanager-framework.github.io](https://agrimanager-framework.github.io/) | auto |

## How the list is built

Every 5 days a GitHub Action runs three scripts, with no manual step:

1. **Search** ([scripts/search.py](scripts/search.py)) queries five free, regularly updated sources for studies from the
   last three weeks whose title or abstract matches a domain term *and* a technology term from
   [config/terms.json](config/terms.json): [Crossref](https://www.crossref.org) (nearly every DOI-registered paper,
   filtered by the date it was indexed, so late-indexed papers are not missed), [arXiv](https://arxiv.org) (preprints),
   [Europe PMC](https://europepmc.org) (PubMed plus bioRxiv and medRxiv), [OpenAlex](https://openalex.org) and, when a key
   is configured, [Semantic Scholar](https://www.semanticscholar.org). Records are merged by DOI, arXiv id or title, and
   each source is optional: if one is unavailable the others still run. Reviews and surveys are excluded.
2. **Detect releases** ([scripts/detect.py](scripts/detect.py)) looks for the study's *own* code, data or weights in the
   abstract and the open-access full text, in Hugging Face models and datasets tagged with the paper's arXiv id, in Zenodo
   records linked to its DOI and, as a last resort, in GitHub repositories whose README quotes the paper title. Links to
   well-known third-party tools, and promises such as "available on request" or "will be released", are ignored. Every
   link is opened; GitHub links are checked through the GitHub API (stars, licence, last update), and links broken by PDF
   line breaks are repaired against the owner's real repositories. Studies without a release are checked again after
   30, 90 and 180 days, because code is often published late.
3. **Build** ([scripts/build.py](scripts/build.py)) writes this page, one page per domain and the CSV/JSON files.

**Status column.** *verified* entries (the first 121) come from three literature reviews in which every release
statement was read by hand; *auto* entries were found by the scripts and may occasionally be wrong. Only openly
accessible full texts are read, so releases mentioned only inside paywalled papers can be missed. 2011 screened
studies have no open release so far and are re-checked over time.

## Contributing

Spotted a missing study, a wrong link or a release that is not the study's own? Open an issue or a pull request
editing `data/studies.json`; to change what is searched, edit `config/terms.json`.

## Licence

Code: MIT. Data (the lists in `data/` and `docs/`): CC BY 4.0. Each linked resource keeps its own licence.
