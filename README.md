# Open AI releases in agriculture, food and livestock

A living list of research studies in **agriculture**, **food science** and **livestock and aquaculture** that apply AI
(large language models, vision-language models, agents, embodied and physical AI, robotics, computer vision, machine
learning and sixteen emerging technologies) **and publicly release their code, data or model weights**, with links.

**225 studies** with at least one open release · 121 checked by hand · 104 found automatically ·
last updated **2026-12-11** (updated automatically every 5 days).

| Domain | Studies | Code | Data | Model weights |
|---|---:|---:|---:|---:|
| [Agriculture](docs/agriculture.md) | 135 | 106 | 64 | 19 |
| [Food](docs/food.md) | 73 | 63 | 38 | 11 |
| [Livestock and aquaculture](docs/livestock-and-aquaculture.md) | 33 | 31 | 16 | 3 |

Browse: [by technology](docs/by-technology.md) · download as [CSV](data/studies.csv) or [JSON](data/studies.json)

**Technologies covered:** Machine learning and deep learning (95), Large language models (64), Computer vision (54), Robotics (26), Vision-language models (25), Foundation models (22), Retrieval-augmented generation and knowledge graphs (18), Hallucination detection (16), Protein language models (12), Quantization and edge deployment (10), Genomic language models (6), Reasoning models (6), Reinforcement fine-tuning (GRPO, RLHF) (5), Distillation (4), Agents and agentic AI (3), Model Context Protocol and tool protocols (3), Model merging and weight-space editing (2), Neuro-symbolic AI (2), Speech and voice assistants (1), Video generation (1)

## Latest additions

| Year | Study | First author | Technologies | Code | Data | Weights | Links | Status |
|---|---|---|---|:-:|:-:|:-:|---|---|
| 2026 | [Leveraging large language models to maintain a branded food product database](https://doi.org/10.1038/s41538-026-00909-1) | Pascal Hauff | Large language models | ✅ | ✅ |  | [DOI](https://doi.org/10.5281/zenodo.18605234)<br>[Zenodo](https://zenodo.org/records/18605234) | auto |
| 2026 | [A parallel convolutional neural network with background removal and lesion segmentation for field plant disease severity classification](https://doi.org/10.1038/s41598-026-51539-2) | Mounes Astani | Computer vision, Machine learning and deep learning | ✅ | ✅ |  | [GitHub](https://github.com/m-hasheminejad/BaSPaC) | auto |
| 2026 | FOLIA: A Vision-Language Foundation Model for Plant Disease Image Analysis | Khang Nguyen Quoc | Computer vision, Machine learning and deep learning, Foundation models, Model merging and weight-space editing |  | ✅ |  | [data.mendeley.com](https://data.mendeley.com/datasets/jb7w4452pg/1) | auto |
| 2026 | [Human systems rival climate in shaping where US crops will be grown](https://doi.org/10.22541/essoar.15013664/v1) | Emily Burchfield | Machine learning and deep learning | ✅ |  |  | [GitHub](https://github.com/eburchfield/tfc_integrative) | auto |
| 2026 | [CropCode: Inverse Procedural Modeling of Occluded Row Crop Geometry from Sparse Multimodal Field Observations](https://doi.org/10.48550/arxiv.2612.13988) | Alloy Das | Distillation | ✅ | ✅ |  | [alloydas.github.io](https://alloydas.github.io/CropCode/) | auto |
| 2026 | [A computational package for image-based determination of agricultural spray parameters on water-sensitive papers](https://doi.org/10.71252/2177-34912026730028) | Wilhan Valasco dos Santos | Computer vision, Machine learning and deep learning | ✅ |  |  | [arsilva87.github.io](https://arsilva87.github.io/hydropaper)<br>[arsilva87.github.io](https://arsilva87.github.io/hydropaper/) | auto |
| 2026 | [pyRZWQM v0.2.0: A python Implementation of the Root Zone Water Quality Model for Agricultural Systems](https://doi.org/10.5194/egusphere-2026-6235) | Balaji Sesha Srikanth Pokuri | Machine learning and deep learning | ✅ |  |  | [GitHub](https://github.com/balajissp/pyRZWQM)<br>[DOI](https://doi.org/10.5281/zenodo.23290617) | auto |
| 2026 | [Bridging the academic–practical gap in plant disease classification: a systematic evaluation of CNNs, vision transformers, and CLIP with prompt design analysis](https://doi.org/10.1007/s11042-026-22057-0) | Wassim Benabbas | Vision-language models |  | ✅ |  | [Zenodo](https://zenodo.org/records/10719742) | auto |
| 2026 | [AgroSense360, a low-cost rover-based IoT and deep learning prototype for crop disease screening and multilingual advisory in smallholder farming](https://doi.org/10.1038/s41598-026-82802-1) | Chika Anyalewechi | Computer vision, Machine learning and deep learning | ✅ | ✅ | ✅ | [GitHub](https://github.com/Mesay-Gemeda/Ginger-disease-detection-using-CNN-and-pertrained-model) ★2<br>[GitHub](https://github.com/AustinChris1/Agrosense360)<br>[Zenodo](https://zenodo.org/records/23485298)<br>[DOI](https://doi.org/10.5281/zenodo.23485298) | auto |
| 2026 | [A Lightweight Class-Imbalance-Aware Deep Learning Model for Maize Leaf Disease Classification and Edge Deployment](https://doi.org/10.33003/fjs-2026-1024-6452) | Emmanuel Olufemi Afolayan | Machine learning and deep learning, Quantization and edge deployment |  | ✅ |  | [data.mendeley.com](https://data.mendeley.com/datasets/6w6gsvghfw) | auto |
| 2026 | [Identification and empirical analysis of ethical risks in the application of generative artificial intelligence to agricultural research](https://doi.org/10.1038/s41598-026-82199-x) | Wei Wei | Large language models, Hallucination detection |  | ✅ |  | [tqwei05.github.io](https://tqwei05.github.io/PlantWild/) | auto |
| 2026 | [DeepPhenoTree-Apple Edition: a multi-site apple phenology RGB annotated dataset with deep learning baseline models.](https://doi.org/10.1186/s13007-026-01591-w) | Metuarea H | Machine learning and deep learning | ✅ |  |  | [GitHub](https://github.com/hereariim/deepphenotree) ★3 | auto |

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
accessible full texts are read, so releases mentioned only inside paywalled papers can be missed. 2869 screened
studies have no open release so far and are re-checked over time.

## Contributing

Spotted a missing study, a wrong link or a release that is not the study's own? Open an issue or a pull request
editing `data/studies.json`; to change what is searched, edit `config/terms.json`.

## Licence

Code: MIT. Data (the lists in `data/` and `docs/`): CC BY 4.0. Each linked resource keeps its own licence.
