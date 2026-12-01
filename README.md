# Open AI releases in agriculture, food and livestock

A living list of research studies in **agriculture**, **food science** and **livestock and aquaculture** that apply AI
(large language models, vision-language models, agents, embodied and physical AI, robotics, computer vision, machine
learning and sixteen emerging technologies) **and publicly release their code, data or model weights**, with links.

**195 studies** with at least one open release · 121 checked by hand · 74 found automatically ·
last updated **2026-12-01** (updated automatically every 5 days).

| Domain | Studies | Code | Data | Model weights |
|---|---:|---:|---:|---:|
| [Agriculture](docs/agriculture.md) | 113 | 92 | 52 | 18 |
| [Food](docs/food.md) | 68 | 58 | 36 | 11 |
| [Livestock and aquaculture](docs/livestock-and-aquaculture.md) | 30 | 28 | 15 | 3 |

Browse: [by technology](docs/by-technology.md) · download as [CSV](data/studies.csv) or [JSON](data/studies.json)

**Technologies covered:** Machine learning and deep learning (76), Large language models (60), Computer vision (46), Robotics (24), Vision-language models (23), Foundation models (21), Retrieval-augmented generation and knowledge graphs (18), Hallucination detection (15), Protein language models (12), Quantization and edge deployment (9), Genomic language models (6), Reasoning models (6), Reinforcement fine-tuning (GRPO, RLHF) (5), Agents and agentic AI (3), Model Context Protocol and tool protocols (3), Distillation (3), Neuro-symbolic AI (2), Speech and voice assistants (1), Video generation (1)

## Latest additions

| Year | Study | First author | Technologies | Code | Data | Weights | Links | Status |
|---|---|---|---|:-:|:-:|:-:|---|---|
| 2026 | [Reliable cherry leaf disease classification using hybrid dual-pooling CNN with confidence calibration and statistical validation](https://doi.org/10.3389/fpls.2026.1909741) | Jasbir Singh Saini | Computer vision, Machine learning and deep learning |  | ✅ |  | [kaggle.com](https://www.kaggle.com/datasets/) | auto |
| 2026 | [Integrating the E3SM Land Model (ELM) and Deep Learning for Drought Forecasting](https://doi.org/10.22541/essoar.15013041/v1) | Andrew Ma | Machine learning and deep learning | ✅ |  |  | [GitHub](https://github.com/Pabbaszadeh/Drought-Forecasting) | auto |
| 2026 | [AgriTriageRS: A VLM-Guided Early-Season Crop Planting Triage from Satellite Time Series](https://doi.org/10.47852/bonviewaia620211095) | Md Tahmid Rashid | Vision-language models |  | ✅ |  | [osf.io](https://osf.io/edka6/?view_only=2ad967336e904a91993a0507353ba90a)<br>[osf.io](https://osf.io/edka6/?view_only=2ad9) | auto |
| 2026 | [Sheep Rapidly Learn to Follow a Drone to Food Rewards](https://doi.org/10.1002/ece3.74752) | Lucia Pedrazzi | Robotics | ✅ |  |  | [GitHub](https://github.com/luciapedrazzi/Sheep-rapidly-learn-to-follow-a-drone-to-food-rewards) | auto |
| 2026 | [Limited utility of diet quality scores in anthropometric prediabetes and diabetes screening models.](https://doi.org/10.1038/s44482-026-00061-3) | Yoo D | Machine learning and deep learning | ✅ | ✅ |  | [GitHub](https://github.com/udaniel/MEDWACS-HEI) | auto |
| 2026 | [Aerial imagery and deep learning accurately estimate maize foliar disease severity](https://doi.org/10.1002/ppj2.70122) | Cole H Hammett | Robotics, Machine learning and deep learning | ✅ |  |  | [GitHub](https://github.com/gagelab/uav4slb) | auto |
| 2026 | [Spatial Generalization of Satellite Image Time Series Foundation Models: Role of Auxiliary Variables as Inputs or Targets in Vegetation Type Mapping](https://doi.org/10.48550/arxiv.2611.37724) | Sarah Brood | Foundation models | ✅ |  | ✅ | [GitHub](https://github.com/nasaharvest/presto) ★290<br>[Zenodo](https://zenodo.org/records/10838982)<br>[GitHub](https://github.com/gastruc/AnySat) ★222 | auto |
| 2026 | [Knowledge compression and knowledge graph-based retrieval-augmented generation for large language models in dairy cow precision feeding](https://doi.org/10.21203/rs.3.rs-11663290/v1) | Bowen Li | Large language models, Retrieval-augmented generation and knowledge graphs | ✅ | ✅ |  | [GitHub](https://github.com/l2933734202-jpg/-) | auto |
| 2026 | [Food Volatile Organic Compounds Safety Monitoring: Structure-Guided Identification of Olfactory-Related Proteins](https://doi.org/10.26599/fshw.2026.9251225) | Shang-Hua Liu | Machine learning and deep learning, Protein language models | ✅ | ✅ |  | [GitHub](https://github.com/LiuSH0402/OlfClass) | auto |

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
accessible full texts are read, so releases mentioned only inside paywalled papers can be missed. 2255 screened
studies have no open release so far and are re-checked over time.

## Contributing

Spotted a missing study, a wrong link or a release that is not the study's own? Open an issue or a pull request
editing `data/studies.json`; to change what is searched, edit `config/terms.json`.

## Licence

Code: MIT. Data (the lists in `data/` and `docs/`): CC BY 4.0. Each linked resource keeps its own licence.
