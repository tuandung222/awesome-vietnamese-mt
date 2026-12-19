# Awesome Vietnamese Machine Translation [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> A curated, research-focused list of datasets, benchmarks, papers, models, and tools for machine translation (MT) involving Vietnamese.

This is an independent community project and is not affiliated with any company or organization. Every entry links to a publicly available paper, dataset, model, or tool. Licenses are noted where the source states one. Always check the original terms before using a resource.

*Links last verified: December 2026.*

## Contents

- [Datasets](#datasets)
  - [English–Vietnamese Parallel Corpora](#englishvietnamese-parallel-corpora)
  - [Large Multilingual Corpora with Vietnamese](#large-multilingual-corpora-with-vietnamese)
  - [Evaluation Benchmarks](#evaluation-benchmarks)
  - [Domain-Specific](#domain-specific)
  - [Low-Resource Language Pairs](#low-resource-language-pairs)
  - [Sino-Nom (Hán-Nôm) Data](#sino-nom-hán-nôm-data)
  - [Code-Mixing and Dialects](#code-mixing-and-dialects)
  - [Post-Editing and Human Annotation](#post-editing-and-human-annotation)
  - [Speech Translation](#speech-translation)
  - [Multimodal Translation](#multimodal-translation)
- [Shared Tasks](#shared-tasks)
- [Papers](#papers)
  - [English–Vietnamese NMT](#englishvietnamese-nmt)
  - [Document-Level MT](#document-level-mt)
  - [Legal Domain](#legal-domain)
  - [Medical Domain](#medical-domain)
  - [Low-Resource Pairs](#low-resource-pairs)
  - [Sino-Nom (Hán-Nôm)](#sino-nom-hán-nôm)
  - [Speech Translation Papers](#speech-translation-papers)
  - [Sign Language Translation](#sign-language-translation)
  - [LLMs and Vietnamese Translation](#llms-and-vietnamese-translation)
  - [Post-Editing and Evaluation](#post-editing-and-evaluation)
- [Models](#models)
  - [Vietnamese-Specific MT Models](#vietnamese-specific-mt-models)
  - [Multilingual NMT Models](#multilingual-nmt-models)
  - [Translation-Specialized LLMs](#translation-specialized-llms)
  - [Speech Translation Models](#speech-translation-models)
  - [Vietnamese and Southeast Asian LLMs](#vietnamese-and-southeast-asian-llms)
  - [Pre-trained Vietnamese Seq2Seq Backbones](#pre-trained-vietnamese-seq2seq-backbones)
- [Reported Results](#reported-results)
- [Evaluation Metrics and Leaderboards](#evaluation-metrics-and-leaderboards)
- [Tools](#tools)
- [Open Problems](#open-problems)
- [Related Lists](#related-lists)
- [Contributing](#contributing)

## Datasets

### English–Vietnamese Parallel Corpora

- [PhoMT](https://github.com/VinAIResearch/PhoMT) - About 3.02M high-quality En–Vi sentence pairs, with the Vietnamese side tone-normalized. [[paper](https://aclanthology.org/2021.emnlp-main.369/)] [[HF](https://huggingface.co/datasets/vinai/PhoMT)] `EMNLP 2021` `Research/educational use only, gated`
- [MTet](https://github.com/vietai/mTet) - About 4.2M multi-domain En–Vi pairs (v2) covering legal, Wikipedia, subtitles, books, medical, and other domains, plus a multi-domain test set. [[paper](https://arxiv.org/abs/2210.05610)] [[blog](https://research.vietai.org/mtet/)] `arXiv 2022` `License: not stated`
- [EnViCorpora](https://github.com/thanhleha-kit/EnViCorpora) - Training, development, and test data bundled for the VLSP 2020 En→Vi news task, combining OpenSubtitles, TED-like, IWSLT'15, EVBCorpus, and ALT data, plus 2M monolingual Vietnamese news sentences. The TED-like set fully contains IWSLT'15. [[paper](https://aclanthology.org/2020.vlsp-1.18/)] `VLSP 2020` `License: upstream terms`
- [CsEnVi Pairwise Parallel Corpora](http://hdl.handle.net/11234/1-1595) - Sentence-aligned Vietnamese–English (about 1.1M pairs) and Vietnamese–Czech corpora built mostly from subtitles and TED transcripts. [[paper](https://aclanthology.org/www.mt-archive.info/15/EAMT-2016-Hoang.pdf)] `EAMT 2016` `CC BY-NC-SA 4.0`
- [IWSLT'15 En–Vi](https://huggingface.co/datasets/IWSLT/mt_eng_vietnamese) - The classic TED-talk benchmark, about 133K training pairs, in the Stanford NMT preprocessed version. It is also on OPUS as `StanfordNLP-NMT`. [[paper](https://aclanthology.org/2015.iwslt-evaluation.11/)] `IWSLT 2015` `License: unknown`
- [EVBCorpus](https://github.com/qhungngo/EVBCorpus) - An En–Vi bilingual corpus of books, fiction, law, news, and subtitles, with about 2.3M sentences in v2.0. Only the EVBNews subsets can be downloaded directly; the full corpus is available from the author on request. `IALP 2012` `License: not stated`
- [ALT (Asian Language Treebank)](https://www2.nict.go.jp/astrec-att/member/mutiyama/ALT/) - About 20K English Wikinews sentences translated into 13 Asian languages, Vietnamese included. It is multi-way parallel (vi with en, ja, zh, km, lo, th, and others), with a standard 18,088/1,000/1,018 split. [[paper](https://aclanthology.org/L16-1249/)] [[HF](https://huggingface.co/datasets/mutiyama/alt)] `LREC 2016` `CC BY 4.0`
- [OPUS-100 (en–vi)](https://huggingface.co/datasets/Helsinki-NLP/opus-100) - An English-centric multilingual corpus with about 1M en–vi pairs. [[paper](https://arxiv.org/abs/2004.11867)] `ACL 2020`

### Large Multilingual Corpora with Vietnamese

- [DocHPLT](https://huggingface.co/datasets/HPLT/DocHPLT) - A document-level translation dataset of 124M English-centric web document pairs in 50 languages; the en–vi subset has about 5.09M document pairs. [[paper](https://aclanthology.org/2025.wmt-1.17/)] `WMT 2025` `CC0-1.0`

En–Vi pair counts below come from the [OPUS API](https://opus.nlpl.eu/opusapi/?source=en&target=vi&preprocessing=moses&version=latest) and were checked in December 2026. Licenses differ by corpus, so check each one on [OPUS](https://opus.nlpl.eu/) ([citation](https://aclanthology.org/L12-1246/)).

| Corpus | En–Vi pairs | Paper |
|---|---:|---|
| CCMatrix v1 (also distributed as NLLB v1) | ~50.1M | [ACL-IJCNLP 2021](https://aclanthology.org/2021.acl-long.507/) |
| OpenSubtitles v2024 | ~37.0M | [LREC 2016](https://aclanthology.org/L16-1147/) |
| CCAligned v1 | ~12.4M | [EMNLP 2020](https://aclanthology.org/2020.emnlp-main.480/) |
| ParaCrawl-Bonus v9 | ~6.3M | [ACL 2020](https://aclanthology.org/2020.acl-main.417/) |
| WikiMatrix v1 | ~1.07M | [EACL 2021](https://aclanthology.org/2021.eacl-main.115/) |
| wikimedia | ~768K | – |
| QED v2.0a | ~338K | – |
| TED2020 v1 | ~326K | [EMNLP 2020](https://aclanthology.org/2020.emnlp-main.365/) |
| NeuLab-TedTalks v1 | ~185K | – |
| ELRC-wikipedia_health | ~126K | – |
| Tatoeba | ~10K | – |

Web-mined corpora such as CCMatrix, CCAligned, and ParaCrawl are noisy. Most work filters them before training (see [Tools](#tools)).

### Evaluation Benchmarks

- [WMT24++](https://huggingface.co/datasets/google/wmt24pp) - WMT24 en→X extended to 55 languages and dialects, including `en-vi_VN`, with 998 segments per pair across the news, social, speech, and literary domains. [[paper](https://aclanthology.org/2025.findings-acl.634/)] `Findings of ACL 2025` `Apache-2.0`
- [FLORES+](https://huggingface.co/datasets/openlanguagedata/flores_plus) - The maintained successor to FLORES-200 (`vie_Latn`), with 997 dev and 1,012 devtest sentences per language. [[repo](https://github.com/openlanguagedata/flores)] [[FLORES-101 paper](https://aclanthology.org/2022.tacl-1.30/)] `CC BY-SA 4.0, gated`
- [NTREX-128](https://github.com/MicrosoftTranslator/NTREX) - News test references for 128 languages, including Vietnamese, translated from WMT19 English sources (about 2K sentences). [[paper](https://aclanthology.org/2022.sumeval-1.4/)] `SUMEval 2022` `CC BY-SA 4.0`
- [DeepSEA](https://github.com/google-research/deep-sea) - A professionally translated benchmark for 12 Southeast Asian languages across five tasks. Its MT task reuses the WMT24++ en→X data, scored with chrF and MetricX-24. [[paper](https://aclanthology.org/2026.emnlp-main.1/)] `EMNLP 2026` `Apache-2.0`
- [BenchMAX](https://github.com/CONE-MT/BenchMAX) - A multilingual LLM evaluation suite in 17 languages, Vietnamese included, with a general translation set (FLORES, TED, WMT24) and a post-edited domain translation set. [[paper](https://aclanthology.org/2025.findings-emnlp.909/)] [[HF](https://huggingface.co/datasets/LLaMAX/BenchMAX_General_Translation)] `Findings of EMNLP 2025` `CC BY 4.0`
- [BOUQuET](https://huggingface.co/datasets/facebook/bouquet) - A multi-way, multi-register benchmark at sentence and paragraph level that includes `vie_Latn`. [[paper](https://arxiv.org/abs/2502.04314)] `arXiv 2025` `CC BY 4.0`
- [MMHB (Massive Multilingual HolisticBias)](https://github.com/facebookresearch/ResponsibleNLP/tree/main/mmhb) - About 6M template-based sentences for measuring gender bias and added toxicity in MT; Vietnamese is in the initial language set. [[paper](https://aclanthology.org/2025.gebnlp-1.35/)] `GeBNLP 2025`
- [Tatoeba Translation Challenge (eng–vie)](https://github.com/Helsinki-NLP/Tatoeba-Challenge) - Test and dev sets of short, everyday sentences (2,500 test pairs for eng–vie). `WMT 2020`
- PhoMT test set and IWSLT'15 tst2012/tst2013 - The two most commonly reported En–Vi test sets (see above).

### Domain-Specific

- [En-ViMedNER](https://huggingface.co/datasets/nhuvo/En-ViMedNER) - 44,892 En–Vi biomedical sentence pairs from 4,392 PubMed abstracts, machine-translated and post-edited by medical experts, with aligned UMLS semantic-type annotations. [[paper](https://aclanthology.org/2026.findings-emnlp.2392/)] `Findings of EMNLP 2026` `CC BY 4.0`
- [MedEV](https://huggingface.co/datasets/nhuvo/MedEV) - About 360K En–Vi medical sentence pairs (340,897 train / 8,982 val / 9,006 test). [[paper](https://aclanthology.org/2024.lrec-main.784/)] `LREC-COLING 2024` `Research use only`
- [MTet legal subset](https://github.com/vietai/mTet) - About 1.13M legal-document pairs inside MTet v2. It is the largest openly described legal En–Vi resource.

### Low-Resource Language Pairs

- [ViKhoMT](https://github.com/NgocTram2711/ViKhoMT) - 10,027 Vietnamese–K'Ho sentence pairs on community health communication, with NMT baselines (M2M-100 performs best). [[paper](https://aclanthology.org/2026.lrec-1.687/)] `LREC 2026` `Research-only license`
- [Tày–Vietnamese Parallel Dataset](https://huggingface.co/datasets/HeyDunaX/tay-vietnamese-nmt) - About 22.8K manually curated Tày–Vietnamese sentence pairs on everyday topics. It has no accompanying paper. `CC BY-NC 4.0`
- [Rhade–Vietnamese MT Dataset](https://huggingface.co/datasets/NIRVLab/rhade-vietnamese-mt) - 17,097 Rhade (Êđê)–Vietnamese sentence pairs, mostly from Bible text and VOV4 broadcasts. It has no accompanying paper. `CC BY-NC 4.0`
- [ViKm-Trans](https://huggingface.co/datasets/tronghuynguyen/ViKm-Translation-Task) - About 28K synthetic Vi→Km pairs: Vietnamese TED2020 sentences translated into Khmer by GPT-4o and filtered by back-translation. [[paper](https://aclanthology.org/2025.paclic-1.4/)] `PACLIC 2025` `Apache-2.0`
- [ViBidirectionMT-Eval](https://huggingface.co/datasets/VLSP2023-MT/ViBidirectionMT-Eval) - Data from the VLSP 2022 Zh↔Vi task (about 300K train pairs) and the VLSP 2023 Lo↔Vi task (100K train pairs), each with 1K dev and 1K test pairs. [[paper](https://arxiv.org/abs/2501.08621)] [[journal](https://doi.org/10.15625/1813-9663/21055)] `JCC 2025` `Apache-2.0, gated`
- [BARTBahnar data](https://github.com/ura-hcmut/BARTBahnar) - About 54K human-annotated Bahnaric–Vietnamese pairs plus about 270K back-translated pairs. [[paper](https://aclanthology.org/2025.lm4uc-1.5/)] `LM4UC 2025`
- [JaViCorpus](https://github.com/ngovinhtn/JaViCorpus) - A compilation of Japanese–Vietnamese parallel data from TED, ALT, Tatoeba, QED, OpenSubtitles, and other sources. Some of its sources, such as JW300, are no longer redistributable. [[paper](https://arxiv.org/abs/1805.07133)] `KSE 2018` `Research only`
- [UPC](https://github.com/haivv/UPC) - About 412K Korean–Vietnamese pairs with Korean word-sense annotation. The repo has samples only; the full corpus is available by request. [[paper](https://www.mdpi.com/2076-3417/10/11/3904)] `Applied Sciences 2020`
- [WMT26 Chinese–Southeast Asian task](https://www2.statmt.org/wmt26/chinese-southeast-asian.html) - Zh↔Vi data (about 20K train pairs, 2K validation, 2K test). The test references are withheld. `WMT 2026` `Non-commercial research`
- KC4MT - News-domain Vi–Zh (500K), Vi–Lo (150K), and Vi–Km (150K) parallel corpora. The paper describes them as public, but no download link could be found. [[paper](https://aclanthology.org/2022.lrec-1.588/)] `LREC 2022`

### Sino-Nom (Hán-Nôm) Data

- [NomNaOCR](https://github.com/ds4v/NomNaOCR) - 2,953 page scans of Lục Vân Tiên, Truyện Kiều, and Đại Việt Sử Ký Toàn Thư with 38,318 text-line patches, used as the OCR front end for image → Nôm → Quốc ngữ pipelines. A sister [NomNaNMT](https://www.kaggle.com/datasets/quandang/nomnanmt) dataset is on Kaggle. [[paper](https://doi.org/10.1109/RIVF55975.2022.10013842)] `RIVF 2022` `Code MIT; data license not stated`
- [Sino_Nom-Vietnamese-Translation](https://huggingface.co/datasets/phucthaiv02/Sino_Nom-Vietnamese-Translation) - 78,922 triples of Hán/Nôm text, Quốc ngữ reading, and modern Vietnamese translation. It is a community dataset with undocumented provenance and no accompanying paper. `Apache-2.0`
- [HanScript2HanViet2ModernViet_Literature](https://huggingface.co/datasets/GooglyEyeSuperman/HanScript2HanViet2ModernViet_Literature) - A community dataset of about 1,100 poems aligned across Han script, Hán-Việt reading, and modern Vietnamese. It has no accompanying paper. `CC BY-SA 4.0`

### Code-Mixing and Dialects

- [VietMix](https://github.com/umd-vietnlp/code-switching) - Naturally occurring Vietnamese–English code-mixed text with expert translations (about 1K test samples), plus an augmentation framework. [[paper](https://aclanthology.org/2026.eacl-long.342/)] `EACL 2026` `Research-only license`
- ViDia2Std - More than 13K pairs for translating Vietnamese dialect text into standard Vietnamese, covering all 63 provinces. Check the paper for data availability. [[paper](https://arxiv.org/abs/2603.10211)] `AAAI 2026`

### Post-Editing and Human Annotation

- [HAT](https://huggingface.co/datasets/apple/hat) - Span-level hallucination annotations by professional translators for MT output in 38 language pairs, including en→vi and vi→en. [[paper](https://aclanthology.org/2026.acl-long.721/)] `ACL 2026` `CC BY-NC-ND 4.0`
- [DivEMT](https://huggingface.co/datasets/GroNLP/divemt) - Keystroke, timing, and edit logs from professional translators who post-edited MT output or translated from scratch, from English into six languages including Vietnamese. [[paper](https://aclanthology.org/2022.emnlp-main.532/)] `EMNLP 2022` `GPL-3.0`
- [VnAPE](https://github.com/tienthanhdhcn/VnAPE) - About 5M Vietnamese pairs of raw and human-corrected machine translations of Chinese novels, for automatic post-editing. [[paper](https://aclanthology.org/2021.alta-1.18/)] `ALTA 2021` `MIT`

### Speech Translation

- [PhoST](https://github.com/VinAIResearch/PhoST) - 508 hours of English speech with Vietnamese subtitles (331K triplets). [[paper](https://www.isca-archive.org/interspeech_2022/nguyen22_interspeech.html)] [[HF](https://huggingface.co/datasets/vinai/PhoST)] `Interspeech 2022` `Research/educational use only, gated`
- [MultiMed-ST](https://github.com/leduckhai/MultiMed-ST) - Many-to-many medical speech translation among Vietnamese, English, German, French, and Chinese (about 290K samples). [[paper](https://aclanthology.org/2025.emnlp-main.599/)] [[HF](https://huggingface.co/datasets/leduckhai/MultiMed-ST)] `EMNLP 2025`
- [MuST-C v1.2 (en–vi)](https://ict.fbk.eu/must-c-release-v1-2/) - TED-talk English audio with translations; release v1.2 added an En→Vi portion. The PhoST authors report noisy alignments in its en–vi dev/test sets. [[paper](https://aclanthology.org/N19-1202/)] `NAACL 2019` `CC BY-NC-ND 4.0`
- [FLEURS](https://huggingface.co/datasets/google/fleurs) - N-way parallel read speech built on FLORES for 102 languages, including `vi_vn`, about 12 hours per language. It can be used to evaluate X↔Vi speech translation. [[paper](https://arxiv.org/abs/2205.12446)] `CC BY 4.0`
- [Bahnar_Vietnamese](https://huggingface.co/datasets/cuong06/Bahnar_Vietnamese) - About 650 hours of Bahnar speech with Bahnar, Vietnamese, and English text. The labels are machine-generated (pseudo-labels), and there is no accompanying paper. `CC BY-NC 4.0`

### Multimodal Translation

- [VISTA-Bench](https://huggingface.co/datasets/lvpokoto/VISTA-Bench) - An image translation benchmark of real-world photos across 10 everyday domains, with OCR, verified translations, and per-image rubrics; Vietnamese is one of about 22 languages. [[paper](https://arxiv.org/abs/2609.37287)] [[code](https://github.com/lvbotenbest/VISTA-BENCH)] `arXiv 2026` `CC BY-NC 4.0`
- MMTIT-Bench - 1,400 human-verified images (documents, scenes, web pages) for end-to-end text-image MT in more than a dozen languages, Vietnamese included. No download link was available at the time of checking. [[paper](https://arxiv.org/abs/2603.23896)] `CVPR 2026`

## Shared Tasks

| Year | Campaign | Task | Link |
|---|---|---|---|
| 2026 | VLSP | Document-level legal En↔Vi translation with models under 3B parameters | [task](https://vlsp.org.vn/vlsp2026/eval/mt_challenge) |
| 2026 | WMT | Chinese–Southeast Asian MT (includes Zh↔Vi) | [task](https://www2.statmt.org/wmt26/chinese-southeast-asian.html) · [findings](https://aclanthology.org/2026.wmt-main.55/) |
| 2026 | WMT | General MT, new Czech→Vietnamese pair with human evaluation | [task](https://www2.statmt.org/wmt26/translation-task.html) · [findings](https://aclanthology.org/2026.wmt-main.48/) |
| 2025 | VLSP | Medical En↔Vi translation with small LLMs (≤3B) | [task](https://vlsp.org.vn/vlsp2025/eval/mmt-lpm) · [overview](https://aclanthology.org/2025.vlsp-1.44/) · [journal overview](https://jcsce.vnu.edu.vn/index.php/jcsce/article/view/6588) |
| 2025 | WMT | General MT, multilingual subtask (En→Vi is an extra target, automatic evaluation only) | [task](https://www2.statmt.org/wmt25/translation-task.html) · [findings](https://aclanthology.org/2025.wmt-1.22/) |
| 2023 | VLSP | Lo↔Vi | [task](https://vlsp.org.vn/vlsp2023/eval/mt) · [report](https://arxiv.org/abs/2501.08621) |
| 2022 | VLSP | Zh↔Vi | [task](http://vlsp.org.vn/vlsp2022/eval/mt) · [report](https://arxiv.org/abs/2501.08621) |
| 2022 | WAT | NICT-SAP task (Vi↔En added, IT and Wikinews domains) | [task](https://lotus.kuee.kyoto-u.ac.jp/WAT/NICT-SAP-Task/index.2022.html) · [overview](https://aclanthology.org/2022.wat-1.1/) |
| 2021 | VLSP | En→Vi (news) and Zh→Vi | [task](http://vlsp.org.vn/vlsp2021/eval/mt) |
| 2020 | VLSP | En→Vi news, the first VLSP MT task | [task](http://vlsp.org.vn/vlsp2020/eval/mt) · [overview](https://aclanthology.org/2020.vlsp-1.18/) |
| 2015 | IWSLT | TED talks, including En–Vi | [overview](https://aclanthology.org/2015.iwslt-evaluation.1/) |

## Papers

Papers in each section are listed from newest to oldest.

### English–Vietnamese NMT

- [MTet: Multi-domain Translation for English and Vietnamese](https://arxiv.org/abs/2210.05610) - Introduces a multi-domain corpus and EnViT5, a bilingual T5 model. `arXiv 2022`
- [HwTscSU's Submissions on WAT 2022 Shared Task](https://aclanthology.org/2022.wat-1.5/) - NICT-SAP systems for En↔Vi and four other languages in the IT and Wikinews domains, ranking first in all IT-domain tasks. `WAT 2022`
- [A Vietnamese-English Neural Machine Translation System](https://www.isca-archive.org/interspeech_2022/nguyen22e_interspeech.html) - VinAI Translate, an mBART-based system for text and speech translation in both directions, evaluated with automatic and human evaluation. `Interspeech 2022`
- [PhoMT: A High-Quality and Large-Scale Benchmark Dataset for Vietnamese-English Machine Translation](https://aclanthology.org/2021.emnlp-main.369/) - A 3M-pair benchmark; fine-tuned mBART gives the strongest results. `EMNLP 2021`
- [Vietnamese-English Translation with Transformer and Back Translation in VLSP 2020 Machine Translation Shared Task](https://aclanthology.org/2020.vlsp-1.13/) - A Transformer with back-translation that ranked first in the VLSP 2020 human evaluation. `VLSP 2020`
- [The UET-ICTU Submissions to the VLSP 2020 News Translation Task](https://aclanthology.org/2020.vlsp-1.14/) - En→Vi news NMT with back-translation, TF-IDF in-domain data selection, fine-tuning, and ensembling. `VLSP 2020`
- [Improving Multilingual Neural Machine Translation For Low-Resource Languages: French, English - Vietnamese](https://aclanthology.org/2020.loresmt-1.8/) - Handles rare words and adds synthetic data in multilingual NMT. `LoResMT 2020`
- [Transformers without Tears: Improving the Normalization of Self-Attention](https://arxiv.org/abs/1910.05895) - Proposes normalization changes for Transformers and reports strong results on low-resource pairs, including IWSLT'15 En→Vi. `IWSLT 2019`
- [Overcoming the Rare Word Problem for low-resource language pairs in Neural Machine Translation](https://aclanthology.org/D19-5228/) - Handles rare and out-of-vocabulary words with embedding–attention links, morphology learning, and WordNet synonyms for En→Vi and Ja→Vi. `WAT 2019`
- [Machine Translation between Vietnamese and English: an Empirical Study](https://arxiv.org/abs/1810.12557) - Builds a large open En–Vi corpus and benchmarks neural models. `arXiv 2018`
- [Towards Neural Phrase-based Machine Translation](https://arxiv.org/abs/1706.05565) - Introduces NPMT, with experiments on IWSLT'15 En–Vi. `ICLR 2018`
- [The English-Vietnamese Machine Translation System for IWSLT 2015](https://aclanthology.org/2015.iwslt-evaluation.12/) - A system submitted to the IWSLT 2015 En–Vi track. `IWSLT 2015`
- [Stanford Neural Machine Translation Systems for Spoken Language Domains](https://aclanthology.org/2015.iwslt-evaluation.11/) - Stanford's NMT systems for IWSLT 2015, the source of the widely used preprocessed En–Vi data. `IWSLT 2015`
- [Phrase translation using a bilingual dictionary and n-gram data: A case study from Vietnamese to English](https://aclanthology.org/W15-0911/) - Translates Vietnamese phrases word by word with a dictionary and reorders them using English n-gram data. `MWE 2015`

### Document-Level MT

- [Rewriting Your Own Draft: When and Why It Helps in Document-Level Translation](https://arxiv.org/abs/2612.08864) - Finds that having an LLM rewrite its sentence-level drafts degrades less than direct translation as context grows, using En–Vi TED as the main pair for the context-window analysis. `PACLIC 2026`
- [DocHPLT: A Massively Multilingual Document-Level Translation Dataset](https://aclanthology.org/2025.wmt-1.17/) - Releases web document pairs for 50 languages, including about 5M en–vi document pairs. `WMT 2025`
- [Exploring Document-Level Neural Machine Translation for English-Vietnamese](https://doi.org/10.1109/NICS51282.2020.9335843) - Compares several context-aware Transformer models on En–Vi translation. `NICS 2020`

### Legal Domain

- [A Data Augmentation Method for English-Vietnamese Neural Machine Translation](https://doi.org/10.1109/ACCESS.2023.3252898) - Improves back-translation by refining the monolingual data and pruning the translation table, evaluated in a legal-domain setting. `IEEE Access 2023`
- [Adapting Neural Machine Translation for English-Vietnamese using Google Translate system for Back-translation](https://eprints.uet.vnu.edu.vn/eprints/id/eprint/3870/) - Adapts a general En→Vi NMT system to the legal domain by back-translating target-side monolingual text. `PACLIC 2019`

### Medical Domain

- [Efficient English-Vietnamese Medical Machine Translation: Insights from the VLSP 2025 Shared Task](https://jcsce.vnu.edu.vn/index.php/jcsce/article/view/6588) - A journal-length overview of the VLSP 2025 medical task: data construction, the ≤3B model constraint, and participant approaches (PEFT, bidirectional training, retrieval augmentation, RL). `VNU JCSCE 2026`
- [Vietnamese–English Medical Domain Machine Translation with LLMs and GRPO Optimization Using Verified Rewards](https://aclanthology.org/2025.vlsp-1.45/) - A VLSP 2025 medical MT system that optimizes an LLM with GRPO and verified rewards. `VLSP 2025`
- [Bilingual English-Vietnamese Medical Translation Model](https://aclanthology.org/2025.vlsp-1.46/) - Fine-tunes Qwen2.5-3B-Instruct with SFT, then GRPO with a BLEU/chrF++ reward and direction-specific adapters. `VLSP 2025`
- [Bosch@AI_Team at MMT 2025: Medical Machine Translation by Bidirectional Training with Small Language Models](https://aclanthology.org/2025.vlsp-1.47/) - Trains small language models in both directions for the VLSP 2025 medical task. `VLSP 2025`
- [Improving Vietnamese-English Medical Machine Translation](https://aclanthology.org/2024.lrec-main.784/) - Releases the MedEV dataset and benchmarks MT systems on it. `LREC-COLING 2024`
- [Enriching Biomedical Knowledge for Low-resource Language Through Large-scale Translation](https://aclanthology.org/2023.eacl-main.228/) - Translates 20M PubMed abstracts from English to Vietnamese to pre-train ViPubmedT5. `EACL 2023`

### Low-Resource Pairs

- [Bahnar–Vietnamese Parallel-Sentence Retrieval: A Low-Resource Case Study with Lexical, Neural, and Hybrid Methods](https://aclanthology.org/2026.aacl-long.59/) - Mines parallel sentences for Bahnar–Vietnamese and also reports Khmer–Vi and Lao–Vi results. `IJCNLP-AACL 2026`
- [Jiutian-MT-8B at WMT26: Faithfulness-First Training for Chinese-Southeast Asian Translation](https://aclanthology.org/2026.wmt-main.181/) - An 8B LLM adapted to Zh↔SEA directions, Vietnamese included, with SFT, faithfulness preference alignment, and self-training. `WMT 2026`
- [VietTayNMT: Directional LoRA for Low-Resource Vietnamese–Tay Neural Machine Translation](https://doi.org/10.1109/MAPR72750.2026.11685759) - Vi↔Tày NMT with dictionary-guided pre-training and direction-specific LoRA adapters, small enough to fine-tune on edge hardware. `MAPR 2026`
- [Leveraging Sentence-oriented Augmentation and Transformer-Based Architecture for Vietnamese-Bahnaric Translation](https://arxiv.org/abs/2601.19124) - Two data-augmentation methods for domain-specific Vi→Bahnaric translation. `arXiv 2026`
- [Towards Improving Low-Resource Machine Translation with Lightweight Training and Synthetic Data: Case Study of Vietnamese - Khmer](https://aclanthology.org/2025.paclic-1.4/) - Lightweight training and LLM-generated synthetic data for Vi–Km translation. `PACLIC 2025`
- [Serving the Underserved: Leveraging BARTBahnar Language Model for Bahnaric-Vietnamese Translation](https://aclanthology.org/2025.lm4uc-1.5/) - Continues pre-training BARTpho on Bahnaric text, then fine-tunes it on bilingual data. `LM4UC 2025`
- [Towards Cultural Bridge by Bahnaric-Vietnamese Translation Using Transfer Learning of Sequence-To-Sequence Pre-training Language Model](https://arxiv.org/abs/2505.11421) - Transfer learning from pre-trained seq2seq models for Bahnaric–Vietnamese. `arXiv 2025`
- [ViBidirectionMT-Eval: Machine Translation for Vietnamese-Chinese and Vietnamese-Lao language pair](https://arxiv.org/abs/2501.08621) - The organizers' report on the VLSP 2022–2023 Vi–Zh and Vi–Lo tasks, with automatic and expert human evaluation. `JCC 2025`
- [An Efficient Approach for Machine Translation on Low-resource Languages: A Case Study in Vietnamese-Chinese](https://arxiv.org/abs/2501.19314) - A VLSP 2022 system that adds TF-IDF-selected monolingual data and synthetic data to mBART for Vi↔Zh. `arXiv 2025`
- [Improving Quality of Vietnamese to Khmer Neural Machine Translation Using Multi-Stage Fine-Tuning Strategy](https://doi.org/10.1007/978-981-96-4288-5_6) - Self-supervised adaptation of a pre-trained model followed by staged fine-tuning on original and augmented Vi–Km data. `SOICT 2024`
- [Improving Chinese-Vietnamese Prototype Neural Machine Translation with Irrelevant Word Detection Denoising](https://doi.org/10.1109/MLNLP63328.2024.10800263) - Retrieves target-side prototype sentences and masks irrelevant words before encoding them for Zh→Vi. `MLNLP 2024`
- [Exploring Low-Resource Machine Translation: Case Study of Lao-Vietnamese Translation](https://doi.org/10.1109/MAPR63514.2024.10660932) - Hyper-parameter tuning, back-translation, and mT5 fine-tuning on the VLSP 2023 Lo–Vi data. `MAPR 2024`
- [VBD-MT Chinese-Vietnamese Translation Systems for VLSP 2022](https://arxiv.org/abs/2308.07601) - mBART with sampling-based back-translation and ensembling. `arXiv 2023`
- [An Effective Method using Phrase Mechanism in Neural Machine Translation](https://arxiv.org/abs/2308.10482) - PhraseTransformer, evaluated on VLSP 2022 Vi↔Zh. `arXiv 2023`
- [Khmer-Vietnamese Neural Machine Translation Improvement Using Data Augmentation Strategies](https://www.informatica.si/index.php/informatica/article/view/4761) - Fine-tunes a multilingual model with back-translation and English-pivot augmentation for Km→Vi. `Informatica 2023`
- [On the scalability of data augmentation techniques for low-resource machine translation between Chinese and Vietnamese](https://doi.org/10.1080/24751839.2023.2186625) - Studies how data augmentation techniques scale for Zh–Vi NMT. `JIT 2023`
- [KC4MT: A High-Quality Corpus for Multilingual Machine Translation](https://aclanthology.org/2022.lrec-1.588/) - News-domain Vi–Zh, Vi–Lo, and Vi–Km parallel corpora. `LREC 2022`
- [Improving Chinese-Vietnamese Neural Machine Translation with Linguistic Differences](https://doi.org/10.1145/3477536) - Data augmentation based on modifier-order differences between Chinese and Vietnamese. `ACM TALLIP 2022`
- [An Efficient Method for Generating Synthetic Data for Low-Resource Machine Translation](https://doi.org/10.1080/08839514.2022.2101755) - Generates synthetic bitext without external resources, evaluated on Zh→Vi and Ja→Vi. `Applied Artificial Intelligence 2022`
- [Improving the Performance of Vietnamese–Korean Neural Machine Translation with Contextual Embedding](https://doi.org/10.3390/app112311119) - Feeds Vietnamese BERT embeddings into a Vi→Ko NMT model, together with Korean word-sense disambiguation. `Applied Sciences 2021`
- [Revisiting Back-Translation for Low-Resource Machine Translation Between Chinese and Vietnamese](https://doi.org/10.1109/ACCESS.2020.3006129) - Studies how much back-translated data helps NMT and SMT in both Zh–Vi directions. `IEEE Access 2020`
- [Evaluating Low-Resource Machine Translation between Chinese and Vietnamese with Back-Translation](https://arxiv.org/abs/2003.02197) - Studies back-translation for Zh–Vi in both NMT and SMT. `arXiv 2020`
- [How Transformer Revitalizes Character-based Neural Machine Translation: An Investigation on Japanese-Vietnamese Translation Systems](https://aclanthology.org/2019.iwslt-1.15/) - Character-level Transformers outperform word-based recurrent systems for Ja→Vi. `IWSLT 2019`
- [Korean-Vietnamese Neural Machine Translation System With Korean Morphological Analysis and Word Sense Disambiguation](https://doi.org/10.1109/ACCESS.2019.2902270) - Builds a large Ko–Vi corpus and preprocesses it with morphological analysis and word segmentation for NMT in both directions. `IEEE Access 2019`
- [Combining Advanced Methods in Japanese-Vietnamese Neural Machine Translation](https://arxiv.org/abs/1805.07133) - Early Ja–Vi NMT systems, with a BPE variant for Vietnamese segmentation. `KSE 2018`
- [Pivoting Methods and Data for Czech-Vietnamese Translation via English](https://aclanthology.org/www.mt-archive.info/15/EAMT-2016-Hoang.pdf) - Compares pivoting methods for Cs↔Vi through English and releases the CsEnVi corpora. `EAMT 2016`
- [Vietnamese to Chinese Machine Translation via Chinese Character as Pivot](https://aclanthology.org/Y13-1024/) - Uses Chinese characters (Hán-Việt correspondences) as a pivot for Vi→Zh translation. `PACLIC 2013`

### Sino-Nom (Hán-Nôm)

- [Direct Image-to-Modern Vietnamese Translation of Han-Nom Manuscripts via Multimodal RLHF Preference Alignment](https://arxiv.org/abs/2607.11434) - Translates images of Hán-Nôm manuscripts directly into modern Vietnamese; preference alignment with DPO works best. `MAPR 2026`
- [Transliteration of Vietnamese National Scripts into Sino-Nom Scripts Using Transformer-based Model](https://doi.org/10.1007/978-3-032-21625-0_10) - Converts Quốc ngữ to Hán-Nôm with a T5 system that routes each input to a Hán or Nôm branch. `ICCIES 2026`
- [Enhancing Named Entity Translation from Classical Chinese to Vietnamese in Traditional Vietnamese Medicine Domain](https://aclanthology.org/2025.inlg-main.25/) - Translates named entities from Classical Chinese into Vietnamese in traditional Vietnamese medicine texts. `INLG 2025`
- [Parallel Corpus Construction for Chinese and Vietnamese in Historical Texts](https://doi.org/10.1007/978-3-031-98164-7_15) - Builds a Classical Chinese–Vietnamese corpus from a Nguyễn-dynasty chronicle, using OCR and an aligner based on Sino-Vietnamese readings. `ICCIES 2025`
- [Transliterating Nom Script into Vietnamese National Script Using Multilingual Neural Machine Translation](https://doi.org/10.1007/978-981-99-7666-9_11) - A multilingual NMT model with shared parameters for Nôm→Quốc ngữ transliteration. `ISDS 2023`
- [Translate Han-Nom to Vietnamese using Neural Machine Translation Methods](https://doi.org/10.1109/ATC58710.2023.10318891) - Compares Transformer and Seq2Seq models for translating Hán-Nôm into modern Vietnamese. `ATC 2023`
- [Improving Transliteration from Nôm Scripts into Vietnamese National Scripts using Class-based Language Model](https://doi.org/10.1145/3605423.3605459) - Adds class-based language models to SMT to handle polyphonic Nôm characters. `ICCTA 2023`
- [Improve the automatic transliteration from Nôm scripts into Vietnamese National scripts by integrating Sino–Vietnamese knowledge into Statistical Machine Translation](https://doi.org/10.1145/3548636.3548647) - Extends Nôm→Quốc ngữ SMT to 10 domains by adding knowledge of Sino-Vietnamese readings. `ITCC 2022`
- [Transliterating Nôm Scripts into Vietnamese National Scripts using Statistical Machine Translation](https://thesai.org/Publications/ViewPaper?Volume=12&Issue=2&Code=IJACSA&SerialNo=5) - Compares SMT approaches for converting Nôm script to Quốc ngữ. `IJACSA 2021`

### Speech Translation Papers

- [PiDA: Phonetically-Informed Data Augmentation for Robust Vietnamese Speech Translation](https://arxiv.org/abs/2606.12911) - Augments training data with noise that mimics ASR errors, making speech translation more robust. `Interspeech 2026`
- [MultiMed-ST: Large-scale Many-to-many Multilingual Medical Speech Translation](https://aclanthology.org/2025.emnlp-main.599/) - A many-to-many medical speech translation benchmark covering five languages, including Vietnamese. `EMNLP 2025`
- [A High-Quality and Large-Scale Dataset for English-Vietnamese Speech Translation](https://www.isca-archive.org/interspeech_2022/nguyen22_interspeech.html) - Introduces PhoST and finds that cascaded systems outperform end-to-end ones. `Interspeech 2022`

### Sign Language Translation

- [A Study of Data Augmentation and Accuracy Improvement in Machine Translation for Vietnamese Sign Language](https://doi.org/10.15625/1813-9663/18025) - Text-level Vietnamese→Vietnamese Sign Language translation that expands 10K sentence pairs to 60K through augmentation. `JCC 2023`

### LLMs and Vietnamese Translation

- [Evaluating Pragmatic Appropriateness in English–Vietnamese Machine Translation with Dyadic Profiles](https://aclanthology.org/2026.wmt-main.16/) - Tests whether giving LLMs sender–recipient profiles improves Vietnamese person reference and politeness when translating workplace requests. `WMT 2026`
- [Effects of Pivot Prompting and Text Type on LLM Translation Quality for the Low-Resource Chinese–Vietnamese Pair: Evidence from COMET and Human Evaluation](https://www.mdpi.com/2076-3417/16/15/7505) - English-pivot prompting raises COMET for Zh→Vi, but human raters find it less faithful on expressive texts. `Applied Sciences 2026`
- [Don't Take it Literally! Idiom-aware Vietnamese Translation via In-context Learning](https://aclanthology.org/2025.ijcnlp-long.97/) - Introduces IDiAT, a Vietnamese–English idiom benchmark, and shows that idiom-aware few-shot prompts improve LLM translation. `IJCNLP-AACL 2025`
- [Findings of the WMT25 General Machine Translation Shared Task: Time to Stop Evaluating on Easy Test Sets](https://aclanthology.org/2025.wmt-1.22/) - The WMT25 overview, where English→Vietnamese is one of the new multilingual-subtask pairs. `WMT 2025`
- [WMT24++: Expanding the Language Coverage of WMT24 to 55 Languages & Dialects](https://aclanthology.org/2025.findings-acl.634/) - New en→vi_VN references and post-edits; LLMs are the strongest systems in every language. `Findings of ACL 2025`
- [SEA-HELM: Southeast Asian Holistic Evaluation of Language Models](https://aclanthology.org/2025.findings-acl.636/) - Holistic evaluation of LLMs for Southeast Asian languages, including FLORES translation in both directions for Vietnamese scored with MetricX-24. `Findings of ACL 2025`
- [Multilingual Machine Translation with Open Large Language Models at Practical Scale: An Empirical Study](https://aclanthology.org/2025.naacl-long.280/) - Introduces GemmaX2-28, a translation LLM for 28 languages including Vietnamese. `NAACL 2025`
- [SeaLLMs 3: Open Foundation and Chat Multilingual Large Language Models for Southeast Asian Languages](https://aclanthology.org/2025.naacl-demo.10/) - Open LLMs for Southeast Asian languages, including Vietnamese, evaluated on translation among other tasks. `NAACL 2025 Demo`
- [SailCompass: Towards Reproducible and Robust Evaluation for Southeast Asian Languages](https://arxiv.org/abs/2412.01186) - A reproducible evaluation suite that includes FLORES-200 En↔Vi. `arXiv 2024`
- [LLaMAX: Scaling Linguistic Horizons of LLM by Enhancing Translation Capabilities Beyond 100 Languages](https://aclanthology.org/2024.findings-emnlp.631/) - Multilingual continual pre-training of Llama models for translation among 102 languages, Vietnamese included. `Findings of EMNLP 2024`
- [Crossing Linguistic Horizons: Finetuning and Comprehensive Evaluation of Vietnamese Large Language Models](https://aclanthology.org/2024.findings-naacl.182/) - Evaluates Vietnamese LLMs on 10 tasks, including PhoMT and OPUS-100 translation. `Findings of NAACL 2024`
- [SeaLLMs - Large Language Models for Southeast Asia](https://aclanthology.org/2024.acl-demos.28/) - LLMs for Southeast Asian languages, with FLORES-200 translation results for Vietnamese. `ACL 2024 Demo`

### Post-Editing and Evaluation

- [HAT: Hallucination Annotation for Translation](https://aclanthology.org/2026.acl-long.721/) - Span-level hallucination annotations across 38 language pairs, including en↔vi, used to benchmark metrics and LLMs as hallucination detectors. `ACL 2026`
- [How effective is machine translation on low-resource code-switching? A case study comparing human and automatic metrics](https://aclanthology.org/2023.findings-acl.893/) - Compares MT systems on monolingual Vietnamese and Vietnamese–English code-switched input and finds automatic metrics alone insufficient. `Findings of ACL 2023`
- [DivEMT: Neural Machine Translation Post-Editing Effort Across Typologically Diverse Languages](https://aclanthology.org/2022.emnlp-main.532/) - Measures how much faster post-editing is than translating from scratch, for En→Vi and five other targets. `EMNLP 2022`
- [Automatic Post-Editing for Vietnamese](https://aclanthology.org/2021.alta-1.18/) - Builds a 5M-pair Vietnamese APE corpus and treats post-editing as monolingual NMT. `ALTA 2021`

## Models

### Vietnamese-Specific MT Models

- [VinAI Translate](https://github.com/VinAIResearch/VinAI_Translate) - mBART-based En↔Vi models (448M parameters) in v1 and v2. Models: [en2vi](https://huggingface.co/vinai/vinai-translate-en2vi-v2), [vi2en](https://huggingface.co/vinai/vinai-translate-vi2en-v2). [[paper](https://www.isca-archive.org/interspeech_2022/nguyen22e_interspeech.html)] `AGPL-3.0, gated`
- [EnViT5 (envit5-translation)](https://huggingface.co/VietAI/envit5-translation) - A bilingual T5 model (275M parameters) for En↔Vi translation; inputs take an `en:` or `vi:` prefix. [[paper](https://arxiv.org/abs/2210.05610)] `OpenRAIL`
- [Opus-MT](https://github.com/Helsinki-NLP/Opus-MT) - Lightweight Marian models: [opus-mt-en-vi](https://huggingface.co/Helsinki-NLP/opus-mt-en-vi), [opus-mt-vi-en](https://huggingface.co/Helsinki-NLP/opus-mt-vi-en), plus several X→vi and vi→X pairs. `Apache-2.0`

### Multilingual NMT Models

- [MITRE](https://huggingface.co/naist-nlp/mitre_913m) - Decoder-only many-to-many NMT models (466M and 913M) for 24 languages, Vietnamese included, that use "register" tokens. [[paper](https://aclanthology.org/2025.acl-long.1052/)] [[code](https://github.com/zhiqu22/mitre)] `ACL 2025` `MIT`
- [NLLB-200](https://huggingface.co/facebook/nllb-200-distilled-600M) - Translates between 200 languages (`vie_Latn`); available as 600M, 1.3B, and 3.3B models and a 54B MoE. [[paper](https://arxiv.org/abs/2207.04672)] `CC BY-NC 4.0`
- [MADLAD-400 MT](https://huggingface.co/google/madlad400-3b-mt) - Multilingual T5 translation models with 3B, 7B, and 10B parameters. [[paper](https://arxiv.org/abs/2309.04662)] `Apache-2.0`
- [M2M-100](https://huggingface.co/facebook/m2m100_418M) - Many-to-many translation among 100 languages that does not route through English. [[paper](https://arxiv.org/abs/2010.11125)] `MIT`
- [mBART-50](https://huggingface.co/facebook/mbart-large-50-many-to-many-mmt) - Multilingual denoising pre-training fine-tuned for translation (`vi_VN`). [[paper](https://arxiv.org/abs/2008.00401)]

### Translation-Specialized LLMs

All of these models list Vietnamese among their supported languages.

- [Hy-MT3](https://huggingface.co/tencent/Hy-MT3-7B) - Translation models in 1.8B, 7B, and 30B-A3B sizes covering 102 languages. Earlier generations: [Hy-MT2](https://huggingface.co/tencent/Hy-MT2-7B) (Apache-2.0), [HY-MT1.5](https://huggingface.co/tencent/HY-MT1.5-7B), [Hunyuan-MT-7B](https://huggingface.co/tencent/Hunyuan-MT-7B). [[paper](https://arxiv.org/abs/2611.27673)] [[code](https://github.com/Tencent-Hunyuan/Hy-MT)] `Apache-2.0`
- [MiLMMT-46](https://huggingface.co/collections/xiaomi-research/milmmt-46) - Gemma 3–based many-to-many translation models (1B, 4B, 12B) for 46 languages, trained with continual pre-training and SFT, then reference-free RL and model merging. [[paper](https://arxiv.org/abs/2602.11961)] [[v1.0 paper](https://arxiv.org/abs/2608.10812)] `Gemma license`
- [TranslateGemma](https://huggingface.co/google/translategemma-4b-it) - Gemma 3 models (4B, 12B, 27B) fine-tuned for translation, evaluated on WMT24++ including en→vi_VN. [[paper](https://arxiv.org/abs/2601.09012)] `Gemma license, gated`
- [Seed-X](https://huggingface.co/ByteDance-Seed/Seed-X-PPO-7B) - A 7B translation LLM covering 28 languages. [[paper](https://arxiv.org/abs/2507.13618)] [[code](https://github.com/ByteDance-Seed/Seed-X-7B)] `Custom license`
- [GemmaX2-28](https://huggingface.co/xiaomi-research/GemmaX2-28-9B-v0.1) - Gemma 2 with continued pre-training and fine-tuning for translation in 28 languages, at 2B and 9B. [[paper](https://aclanthology.org/2025.naacl-long.280/)] [[code](https://github.com/xiaomi-research/gemmax)] `Gemma license`
- [X-ALMA](https://huggingface.co/haoranxu/X-ALMA-13B-Group4) - Plug-and-play language modules on a shared base model; Vietnamese is in Group 4. [[paper](https://arxiv.org/abs/2410.03115)] [[code](https://github.com/fe1ixxu/ALMA)] `ICLR 2025` `MIT`
- [LLaMAX](https://github.com/CONE-MT/LLaMAX) - Llama 2/3 models with multilingual continual pre-training for translation among 102 languages, for example [LLaMAX3-8B-Alpaca](https://huggingface.co/LLaMAX/LLaMAX3-8B-Alpaca). [[paper](https://aclanthology.org/2024.findings-emnlp.631/)] `MIT (Llama terms may apply)`

Tower and Tower-Plus do not include Vietnamese.

### Speech Translation Models

- [SeaLLMs-Audio](https://huggingface.co/SeaLLMs/SeaLLMs-Audio-7B) - A 7B audio-language model for Indonesian, Thai, Vietnamese, English, and Chinese whose tasks include speech-to-text translation. [[paper](https://arxiv.org/abs/2511.01670)] [[code](https://github.com/DAMO-NLP-SG/SeaLLMs-Audio)] `SeaLLMs license`
- [SeamlessStreaming](https://huggingface.co/facebook/seamless-streaming) - Simultaneous speech-to-text and speech-to-speech translation built on SeamlessM4T v2, sharing its language coverage. [[paper](https://arxiv.org/abs/2312.05187)] `CC BY-NC 4.0`
- [SeamlessM4T v2](https://huggingface.co/facebook/seamless-m4t-v2-large) - Translates speech and text, Vietnamese included. [[paper](https://arxiv.org/abs/2312.05187)] [[code](https://github.com/facebookresearch/seamless_communication)] `CC BY-NC 4.0`
- [Whisper](https://github.com/openai/whisper) - Multilingual speech recognition models that also translate Vietnamese and other speech into English (X→En only; the `turbo` model is not trained for translation). [[paper](https://arxiv.org/abs/2212.04356)] `MIT`

### Vietnamese and Southeast Asian LLMs

- [SEA-LION](https://github.com/aisingapore/sealion) - Open LLMs for Southeast Asian languages (v3, v4, and later), including Vietnamese. [[paper](https://arxiv.org/abs/2504.05747)] `IJCNLP-AACL 2025`
- [Babel](https://huggingface.co/Tower-Babel/Babel-9B-Chat) - Open multilingual LLMs (9B and 83B) for the 25 most-spoken languages, Vietnamese included, evaluated on FLORES-200 translation among other tasks. [[paper](https://arxiv.org/abs/2503.00865)]
- [Sailor2](https://github.com/sail-sg/sailor2) - Open multilingual LLMs for Southeast Asia (1B–20B). [[paper](https://arxiv.org/abs/2502.12982)] `Apache-2.0`
- [SeaLLMs](https://huggingface.co/SeaLLMs/SeaLLMs-v3-7B-Chat) - Chat LLMs for Southeast Asian languages. [[paper](https://aclanthology.org/2025.naacl-demo.10/)] `Custom license`
- [PhoGPT](https://github.com/VinAIResearch/PhoGPT) - Generative models pre-trained for Vietnamese, in 4B and 7.5B sizes. [[paper](https://arxiv.org/abs/2311.02945)] `BSD-3-Clause, gated`
- [VinaLLaMA](https://huggingface.co/vilm/vinallama-7b-chat) - A Vietnamese foundation model built on LLaMA. [[paper](https://arxiv.org/abs/2312.11011)] `Llama 2 license`

### Pre-trained Vietnamese Seq2Seq Backbones

These models were not evaluated on translation in their papers, but they are common starting points for fine-tuning MT models.

- [BARTpho](https://github.com/VinAIResearch/BARTpho) - Monolingual Vietnamese BART at syllable and word level. The repo also hosts the tone-normalization script that PhoMT uses. [[paper](https://www.isca-archive.org/interspeech_2022/tran22b_interspeech.html)] `Interspeech 2022` `MIT`
- [ViT5](https://github.com/vietai/ViT5) - A Vietnamese T5 model; the bilingual variant, EnViT5, is described in the MTet paper. [[paper](https://aclanthology.org/2022.naacl-srw.18/)] `NAACL SRW 2022` `MIT`

## Reported Results

Case-sensitive SacreBLEU on the **PhoMT test set**, as reported in each source paper. The numbers come from different papers and setups, so treat them as reference points rather than a controlled comparison.

| System | En→Vi | Vi→En | Source |
|---|---:|---:|---|
| M2M-100 1.2B | 35.83 | 31.15 | [MTet](https://arxiv.org/abs/2210.05610), Table 1 |
| Google Translate (2021) | 39.86 | 35.76 | [PhoMT](https://aclanthology.org/2021.emnlp-main.369/), Table 2 |
| Bing Translator (2021) | 40.37 | 35.74 | PhoMT, Table 2 |
| Transformer-base | 42.12 | 37.19 | PhoMT, Table 2 |
| Transformer-big | 42.94 | 37.83 | PhoMT, Table 2 |
| mBART (fine-tuned on PhoMT) | 43.46 | 39.78 | PhoMT, Table 2 |
| EnViT5-base (MTet only) | 43.87 | 39.57 | MTet, Table 1 |
| VinAI Translate v1 | 44.29 | 40.42 | [VinAI Translate](https://www.isca-archive.org/interspeech_2022/nguyen22e_interspeech.html), Table 1 |
| EnViT5-base (MTet + PhoMT) † | 45.47 | 40.57 | MTet, Table 1 |

† **Test contamination:** about 10K training pairs in mTet-v2 also appear in the PhoMT test set ([vietai/mTet#13](https://github.com/vietai/mTet/issues/13)). Scores on PhoMT test for models trained on mTet-v2 should be read with care.

On **IWSLT'15 En→Vi**, results are usually reported as *tokenized* BLEU (multi-bleu.perl), which cannot be compared with SacreBLEU. For example, [Transformers without Tears](https://arxiv.org/abs/1910.05895) reports 32.79.

## Evaluation Metrics and Leaderboards

- [sacreBLEU](https://github.com/mjpost/sacrebleu) - Computes BLEU, chrF/chrF++, and TER reproducibly. Always report the signature. [[paper](https://aclanthology.org/W18-6319/)]
- [COMET](https://github.com/Unbabel/COMET) - Neural MT metrics built on XLM-R, whose language list includes Vietnamese. Models include `wmt22-comet-da` (Apache-2.0) and the gated non-commercial XCOMET and CometKiwi (QE) models. [[xCOMET paper](https://arxiv.org/abs/2310.10482)]
- [MetricX](https://github.com/google-research/metricx) - mT5-based metrics, both reference-based and QE (MetricX-23 and MetricX-24); used by SEA-HELM and WMT24++. `Apache-2.0`
- [SEA-HELM](https://github.com/aisingapore/SEA-HELM) - Evaluation suite for LLMs that includes Vietnamese FLORES translation. Results are on the [SEA-HELM leaderboard](https://leaderboard.sea-lion.ai/). `MIT`
- [SeaEval](https://github.com/SeaEval/SeaEval) - A benchmark for multilingual foundation models that includes FLORES Vi→En translation alongside reasoning and cultural tasks. [[paper](https://aclanthology.org/2024.naacl-long.22/)] `NAACL 2024`

## Tools

### Vietnamese Text Processing

- [VnCoreNLP](https://github.com/vncorenlp/VnCoreNLP) - A toolkit for word segmentation, POS tagging, NER, and dependency parsing. [[paper](https://aclanthology.org/N18-5012/)] `GPL-3.0`
- [RDRsegmenter](https://github.com/datquocnguyen/RDRsegmenter) - A fast Vietnamese word segmenter; PhoMT used it for sentence segmentation. [[paper](https://aclanthology.org/L18-1410/)] `Apache-2.0`
- [underthesea](https://github.com/undertheseanlp/underthesea) - A Python toolkit with Vietnamese NLP modules; recent versions describe themselves as an agentic AI toolkit. `Apache-2.0`
- [pyvi](https://github.com/trungtv/pyvi) - A lightweight Vietnamese tokenizer and POS tagger. `MIT`

### Sentence Alignment and Filtering

- [Vecalign](https://github.com/thompsonb/vecalign) - Embedding-based sentence alignment that runs in linear time and space. [[paper](https://aclanthology.org/D19-1136/)] `Apache-2.0`
- [Bleualign](https://github.com/rsennrich/Bleualign) - Aligns sentences using an MT translation of one side; PhoMT used it in its alignment ensemble. `GPL-2.0`
- [LaBSE](https://huggingface.co/sentence-transformers/LaBSE) - Language-agnostic sentence embeddings for 109 languages, often used to mine and filter bitext. `Apache-2.0`
- [Bicleaner AI](https://github.com/bitextor/bicleaner-ai) - A neural classifier for filtering noisy parallel corpora. `GPL-3.0`
- KC4Align - Sentence alignment that combines Vecalign-style embeddings with length ratios, evaluated on noisy Vietnamese–Lao documents. [[paper](https://aclanthology.org/2021.paclic-1.38/)] `PACLIC 2021`

### Hán-Nôm

- [Kim Hán Nôm](https://kimhannom.fit.hcmus.edu.vn/) - A free academic web tool for Hán-Nôm OCR, layout analysis, and Hán-Nôm↔Quốc ngữ transliteration, with experimental translation.

## Open Problems

Gaps found while compiling this list. Contributions here are especially welcome.

- **Legal-domain MT:** there is no peer-reviewed public En–Vi legal MT benchmark; the VLSP 2026 task is the first dedicated effort, and its proceedings were not yet online in December 2026.
- **Word segmentation for NMT:** no dedicated study of how Vietnamese word segmentation (syllable vs. word, BPE, SentencePiece) affects En–Vi NMT.
- **Quality estimation and human judgments:** no public Vietnamese MQM, DA, or QE dataset was found; WMT25 evaluated En→Vi automatically only.
- **Gender bias and robustness:** few studies on gender bias, missing diacritics, or typos in Vietnamese MT.
- **Document-level MT:** large training data now exists (DocHPLT), but there is no dedicated Vietnamese document-level test set.
- **Hán-Nôm:** few public, documented parallel corpora; most work appears outside the ACL Anthology.
- **Ethnic minority languages:** recent datasets exist for Bahnaric, Tày, K'Ho, and Êđê, but almost nothing for Mường, H'Mông, Nùng, Thái, Cham, Jrai, Khmer Krom, and others.
- **Sign language:** no public video-based Vietnamese Sign Language translation corpus with Vietnamese text translations.
- **Test contamination:** overlap between widely used training corpora and test sets (see the [PhoMT note](#reported-results)).

## Related Lists

- [awsome-vietnamese-nlp](https://github.com/vndee/awsome-vietnamese-nlp) - A general list of Vietnamese NLP resources.
- [NLP-Vietnamese-progress](https://github.com/undertheseanlp/NLP-Vietnamese-progress) - Tracks the state of the art across Vietnamese NLP tasks, with a machine translation page.
- [SEACrowd](https://github.com/SEACrowd/seacrowd-datahub) - A data hub with standardized loaders for Southeast Asian datasets, including Vietnamese MT corpora. [[paper](https://aclanthology.org/2024.emnlp-main.296/)]
- [Vietnamese_LLMs](https://github.com/VietnamAIHub/Vietnamese_LLMs) - Resources for Vietnamese LLMs.
- [vnlp-outline](https://github.com/kanjirz50/vnlp-outline) - An outline of Vietnamese NLP resources.

## Contributing

Contributions are welcome! Please read the [contribution guidelines](CONTRIBUTING.md) first.

## License

[![CC0](https://licensebuttons.net/p/zero/1.0/88x31.png)](https://creativecommons.org/publicdomain/zero/1.0/)

To the extent possible under law, the contributors have waived all copyright and related rights to this work.
