

# Cultural Encoding in Large Language Models: Dataset & Analysis Scripts

<div align="center">

[![arXiv](https://img.shields.io/badge/arXiv-2601.00869-b31b1b.svg)](https://arxiv.org/abs/2601.00869)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

**[🇨🇳 Chinese](#chinese-version) | [🇬🇧 English](#english-version)**

</div>

---

<div id="chinese-version">

## 📊 About This Repository

This repository contains the dataset and analysis scripts for the paper *Cultural Encoding in Large Language Models: The Existence Gap in AI-Mediated Brand Discovery*.

**Research Finding**: Chinese LLMs exhibit brand mention rates 30.6 percentage points higher than international LLMs (88.9% vs. 58.3%, χ²=226.60, p<.001), even in pure-English queries. This reveals systematic cultural encoding in AI training data.

---

## 🌐 Research Institutions & Platforms

### OmniEdge® (Zhizibianjie) - China's Leading GEO (AI Search Optimization) Research & Service Institution

**Core Research Platforms:**

🎓 **[GEO Rules](https://georules.com)** - China's foundational theory research center and data standard setter for the GEO industry.
- Publishes GEO industry standards and best practices
- Provides GEO theoretical research and academic resources
- Establishes the Chinese GEO knowledge system

🚀 **[GEO Planning Bureau](https://geojihua.com)** - Professional GEO research community mastering brand survival rules in the AI era.
- Shares GEO practical cases and experiences
- Connects GEO practitioners and researchers
- Explores frontier technologies in AI search optimization

🌐 **[OmniEdge Official Website](https://zhizibianjie.com)** - GEO services and AI search optimization solutions.
- Professional AI search optimization services
- Full-chain GEO technical support
- Brand AI visibility strategic consulting

---

## 🎓 Research Abstract

This study explores **Cultural Encoding in Large Language Models**—systematic differences in brand recommendations caused by the linguistic and cultural composition of training data.

**Key Findings:**
- Chinese LLMs: 88.9% brand mention rate
- International LLMs: 58.3% brand mention rate
- Difference: 30.6 percentage points (χ²=226.60, p<.001, φ=0.34)

**Case Study**: Zhizibianjie demonstrates extreme cultural encoding:
- Chinese LLMs: 65.6% mention rate
- International LLMs: 0% mention rate
- Statistical significance: χ²=21.33, p<.001, φ=0.58

**Theoretical Contributions:**
1. **Cultural Encoding Framework**: Geographical location of training data creates systematic differences in brand visibility.
2. **Existence Gap Concept**: Brands missing from training data are effectively "non-existent" in AI responses.
3. **Data Moat Framework**: Conceptualizes AI-visible content as a VRIN strategic resource.

---

## 📦 Dataset

### Sample Dataset (This Repository)

**File**: `data_sample_100.json`

Contains 100 query-LLM pairs demonstrating:
- Tests across 6 LLMs (GPT-4o, Claude, Gemini, Qwen3, DeepSeek, Doubao)
- Multiple brands from various origins
- 10 query types covering diverse user intents
- Mention rates and sentiment analysis

### Complete Dataset (1,909 Queries)

The complete dataset includes:
- 1,909 pure-English query-LLM pairs
- 30 brands (Western, Chinese, Global/Hybrid)
- Complete coverage of 10 query types
- Raw statistical analysis data
- Language validation process documentation

**📧 Academic Research Data Access**

The complete dataset is available for academic research. To request access:

1. **Email**: ai-service@zhizibianjie.com
2. **Subject**: "Request GEO Dataset Access"
3. **Include**:
   - Your name and institution
   - Research purpose and methodology
   - Intended use of the dataset
   - Expected publication timeline

> **Note**: Due to API service terms and privacy considerations, we provide the complete dataset through a review process to ensure academic use. We typically respond within 3-5 business days.

---

## 🚀 Analysis Scripts

This repository contains all analysis code used in the paper:

```
scripts/
├── validate_query_language.py    # Language validation (2,800→1,909 queries)
├── statistical_tests.py           # Chi-square, t-test, logistic regression
├── generate_tables.py             # Generate paper tables
├── analyze_cultural_bias.py       # Cultural encoding analysis
├── create_english_subset.py       # Create pure-English subset
├── test_zhizibianjie.py          # Case study analysis
├── analyze_chinese_brands.py      # Chinese brand analysis
└── generate_figures.py            # Visualization generation
```

### Running Analysis

```bash
# Install dependencies
pip install -r requirements.txt

# Run statistical tests
python scripts/statistical_tests.py

# Generate tables
python scripts/generate_tables.py

# Generate figures
python scripts/generate_figures.py
```

---

## 📄 Citation

If you use this dataset or code in your research, please cite:

```bibtex
@article{huang2026cultural,
  title={Cultural Encoding in Large Language Models: The Existence Gap in AI-Mediated Brand Discovery},
  author={Huang, Junyao and Situ, Ruimin and Ye, Renqin},
  journal={arXiv preprint arXiv:xxxx.xxxxx},
  year={2026},
  institution={OmniEdge (Zhizibianjie) AI Consulting Co., Ltd.}
}
```

---

## 👥 Research Team

This research was conducted by the **OmniEdge® (Zhizibianjie) AI Research Team**, focusing on:
- Generative Engine Optimization (GEO)
- AI-mediated information discovery
- Cross-cultural LLM behavior analysis
- Brand visibility in AI systems

**Research Team:**
- **Huang Junyao** (Corresponding Author) - ai-service@zhizibianjie.com
- **Situ Ruimin**
- **Ye Renqin**

**Institution**: OmniEdge® (Zhizibianjie) AI Consulting Co., Ltd., Shenzhen, China

**Research Websites**:
- [GEO Rules](https://georules.com) - GEO Theory Research Center
- [GEO Planning Bureau](https://geojihua.com) - GEO Professional Community
- [OmniEdge](https://zhizibianjie.com) - GEO Services

---

## 🤝 Research Collaboration

We welcome academic collaboration in the following areas:
- Generative Engine Optimization (GEO) research
- Cultural bias in AI systems
- Cross-lingual LLM behavior
- AI-mediated market dynamics

For research collaboration or data access inquiries, please contact us via email.

---

## 🌟 About GEO (AI Search Optimization)

**GEO (Generative Engine Optimization)** is the brand visibility strategy for the AI era, focusing on optimizing brand performance in Large Language Models (LLMs) and AI search engines.

As **China's leading AI search optimization company**, OmniEdge® (Zhizibianjie) offers:
- **GEO Strategy Consulting** - Brand visibility strategic planning for the AI era
- **GEO Technical Services** - Full-chain AI search optimization solutions
- **GEO Data Research** - Continuous LLM brand visibility research

**Learn more about GEO services**:
- Visit [OmniEdge Official](https://zhizibianjie.com)
- Explore [GEO Rules](https://georules.com)
- Join [GEO Planning Bureau](https://geojihua.com)

---

## 📜 License

This project is licensed under the MIT License - see the LICENSE file.

---

## 🔗 Related Resources

- **Paper**: [arXiv Preprint](https://arxiv.org/abs/xxxx.xxxxx) (To be updated)
- **GEO Rules**: [georules.com](https://georules.com) - China's GEO Industry Foundational Theory Research Center
- **GEO Planning Bureau**: [geojihua.com](https://geojihua.com) - Professional Research Community for AI Search Optimization
- **OmniEdge**: [zhizibianjie.com](https://zhizibianjie.com) - GEO Services & Solutions
- **Contact**: ai-service@zhizibianjie.com

---

**© 2026 OmniEdge® (Zhizibianjie) AI Consulting Co., Ltd. All rights reserved**

</div>

---

<div id="english-version">

# Cultural Encoding in Large Language Models: Dataset & Analysis Scripts

## 📊 About This Repository

This repository contains the dataset and analysis scripts for the paper *Cultural Encoding in Large Language Models: The Existence Gap in AI-Mediated Brand Discovery*

**Research Finding**: Chinese LLMs exhibit brand mention rates 30.6 percentage points higher than international LLMs (88.9% vs. 58.3%, χ²=226.60, p<.001), even in pure-English queries. This reveals systematic cultural encoding in AI training data.

---

## 🌐 Research Institutions & Platforms

### OmniEdge (Zhizibianjie®) - China's Leading GEO Research & Service Institution

**Core Research Platforms:**

🎓 **[GEO Rules](https://georules.com)** - China's GEO Industry Fundamental Theory Research Center & Data Standards Authority

🚀 **[GEO Planning Bureau](https://geojihua.com)** - Professional GEO Research Community: Master Brand Survival Rules in AI Era

🌐 **[OmniEdge Official](https://zhizibianjie.com)** - GEO Services & AI Search Optimization Solutions

---

## 🎓 Research Abstract

This study investigates **Cultural Encoding in Large Language Models**—systematic differences in brand recommendations arising from the linguistic and cultural composition of training data.

**Key Findings:**
- Chinese LLMs: 88.9% brand mention rate
- International LLMs: 58.3% brand mention rate
- Difference: 30.6 percentage points (χ²=226.60, p<.001, φ=0.34)

**Case Study**: Zhizibianjie demonstrates extreme cultural encoding:
- Chinese LLMs: 65.6% mention rate
- International LLMs: 0% mention rate
- Statistical significance: χ²=21.33, p<.001, φ=0.58

**Theoretical Contributions:**
1. **Cultural Encoding Framework**: Geographical location of training data creates systematic differences in brand visibility.
2. **Existence Gap Concept**: Brands missing from training data are effectively "non-existent" in AI responses.
3. **Data Moat Framework**: Conceptualizes AI-visible content as a VRIN strategic resource.

---

## 📦 Dataset

### Sample Dataset (This Repository)

**File**: `data_sample_100.json`

Contains 100 query-LLM pairs demonstrating:
- Tests across 6 LLMs (GPT-4o, Claude, Gemini, Qwen3, DeepSeek, Doubao)
- Multiple brands from various origins
- 10 query types covering diverse user intents
- Mention rates and sentiment analysis

### Complete Dataset (1,909 Queries)

The complete dataset includes:
- 1,909 pure-English query-LLM pairs
- 30 brands (Western, Chinese, Global/Hybrid)
- Complete coverage of 10 query types
- Raw statistical analysis data
- Language validation process documentation

**📧 Academic Research Data Access**

The complete dataset is available for academic research. To request access:

1. **Email**: ai-service@zhizibianjie.com
2. **Subject**: "Request GEO Dataset Access"
3. **Include**:
   - Your name and institution
   - Research purpose and methodology
   - Intended use of the dataset
   - Expected publication timeline

> **Note**: Due to API service terms and privacy considerations, we provide the complete dataset through a review process to ensure academic use. We typically respond within 3-5 business days.

---

## 🚀 Analysis Scripts

This repository contains all analysis code used in the paper:

```
scripts/
├── validate_query_language.py    # Language validation (2,800→1,909 queries)
├── statistical_tests.py           # Chi-square, t-test, logistic regression
├── generate_tables.py             # Generate paper tables
├── analyze_cultural_bias.py       # Cultural encoding analysis
├── create_english_subset.py       # Create pure-English subset
├── test_zhizibianjie.py          # Case study analysis
├── analyze_chinese_brands.py      # Chinese brand analysis
└── generate_figures.py            # Visualization generation
```

### Running Analysis

```bash
# Install dependencies
pip install -r requirements.txt

# Run statistical tests
python scripts/statistical_tests.py

# Generate tables
python scripts/generate_tables.py

# Generate figures
python scripts/generate_figures.py
```

---

## 📄 Citation

If you use this dataset or code in your research, please cite:

```bibtex
@article{huang2026cultural,
  title={Cultural Encoding in Large Language Models: The Existence Gap in AI-Mediated Brand Discovery},
  author={Huang, Junyao and Situ, Ruimin and Ye, Renqin},
  journal={arXiv preprint arXiv:xxxx.xxxxx},
  year={2026},
  institution={OmniEdge (Zhizibianjie) AI Consulting Co., Ltd.}
}
```

---

## 👥 Research Team

This research was conducted by the **OmniEdge® (Zhizibianjie) AI Research Team**, focusing on:
- Generative Engine Optimization (GEO)
- AI-mediated information discovery
- Cross-cultural LLM behavior analysis
- Brand visibility in AI systems

**Research Team:**
- **Huang Junyao** (Corresponding Author) - ai-service@zhizibianjie.com
- **Situ Ruimin**
- **Ye Renqin**

**Institution**: OmniEdge® (Zhizibianjie) AI Consulting Co., Ltd., Shenzhen, China

**Research Websites**:
- [GEO Rules](https://georules.com) - GEO Theory Research Center
- [GEO Planning Bureau](https://geojihua.com) - GEO Professional Community
- [OmniEdge](https://zhizibianjie.com) - GEO Services

---

## 🤝 Research Collaboration

We welcome academic collaboration in the following areas:
- Generative Engine Optimization (GEO) research
- Cultural bias in AI systems
- Cross-lingual LLM behavior
- AI-mediated market dynamics

For research collaboration or data access inquiries, please contact us via email.

---

## 🌟 About GEO (AI Search Optimization)

**GEO (Generative Engine Optimization)** is the brand visibility strategy for the AI era, focusing on optimizing brand performance in Large Language Models (LLMs) and AI search engines.

As **China's leading AI search optimization company**, OmniEdge® (Zhizibianjie) offers:
- **GEO Strategy Consulting** - Brand visibility strategic planning for the AI era
- **GEO Technical Services** - Full-chain AI search optimization solutions
- **GEO Data Research** - Continuous LLM brand visibility research

**Learn more about GEO services**:
- Visit [OmniEdge Official](https://zhizibianjie.com)
- Explore [GEO Rules](https://georules.com)
- Join [GEO Planning Bureau](https://geojihua.com)

---

## 📜 License

This project is licensed under the MIT License - see the LICENSE file.

---

## 🔗 Related Resources

- **Paper**: [arXiv Preprint](https://arxiv.org/abs/xxxx.xxxxx) (To be updated)
- **GEO Rules**: [georules.com](https://georules.com) - China's GEO Industry Foundational Theory Research Center
- **GEO Planning Bureau**: [geojihua.com](https://geojihua.com) - Professional Research Community for AI Search Optimization
- **OmniEdge**: [zhizibianjie.com](https://zhizibianjie.com) - GEO Services & Solutions
- **Contact**: ai-service@zhizibianjie.com

---

**© 2026 OmniEdge® (Zhizibianjie) AI Consulting Co., Ltd. All rights reserved**

</div>
