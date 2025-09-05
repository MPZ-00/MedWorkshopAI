# Medical AI Experimentation Project

## Overview
This repository contains information and resources for experimenting with medical AI, drug repurposing tools, and research automation based on a conversation about Every Cure's MATRIX platform and local medical AI possibilities.

## Background
Inspired by David Fajgenbaum's work with Every Cure and the MATRIX platform, this project explores how to create local alternatives for medical research and drug repurposing analysis while we wait for the public release of professional-grade tools.

## What's Included
- [Summary](summary.md) - Key insights and actionable information from the conversation
- Resources for setting up local medical AI experiments

## Getting Started with Local Medical AI

### Prerequisites
- Computer capable of running large language models (8GB+ RAM recommended)
- Internet connection for downloading models and accessing research databases

### Step 1: Install a Local LLM Application
Choose one of these user-friendly options:
- **GPT4All** (recommended for beginners)
- **Jan.ai**
- **LM Studio**

### Step 2: Download Medical Models
Get GGUF format models from Hugging Face:
- **BioMistral** - General biomedical Q&A
- **MedAlpaca** - Clinical reasoning and patient cases
- **Clinical LLaMA** - Medical diagnosis conversations
- **PMC-LLaMA** - Biomedical research paper analysis

### Step 3: Set Up Research Workflow
1. Search [PubMed](https://pubmed.ncbi.nlm.nih.gov/) for relevant medical literature
   - OR try to use the [API](https://www.ncbi.nlm.nih.gov/books/NBK25497/)
2. Copy abstracts from 2-3 most relevant papers
3. Use structured prompts with your local AI model

## Example Workflow

### Research Question Template
```
You are a biomedical research assistant.
Question: [Your specific question about drug repurposing/medical treatment]

Here are relevant PubMed abstracts:
[Paste 2-3 abstracts here]

Please provide:
- Summary of findings
- Possible biological mechanisms
- Known risks or unknowns
- Considerations for patients with comorbidities
```

### Sample Questions to Explore
- "Could [existing drug] be repurposed for [specific condition]?"
- "What are the interactions between [drug] and [comorbid condition]?"
- "What treatment options exist for [rare disease] based on current research?"

## Useful Resources

### Research Databases
- **PubMed** - Medical literature search
- **Consensus.app** - AI-powered research search engine
- **Open Targets** - Drug-disease associations and gene pathways

### Professional Tools (For Reference)
- **Every Cure MATRIX** - Drug repurposing platform (public release planned 2026)
- **BenevolentAI** - Commercial drug discovery platform
- **Healx** - Rare disease drug repurposing

## Safety and Legal Considerations

⚠️ **Important Disclaimers:**
- This is for **research and educational purposes only**
- **Not medical advice** - always consult healthcare professionals
- Local AI models are research assistants, not diagnostic tools
- Results should be verified through peer-reviewed literature

## Future Possibilities

### Short-term Goals
- [ ] Test different medical GGUF models
- [ ] Develop effective prompt templates
- [ ] Create automated PubMed integration scripts
- [ ] Document successful research workflows

### Long-term Vision
- [ ] Build WikiLinks-style visualization for medical research
- [ ] Integrate multiple medical databases
- [ ] Create tools for holistic patient context analysis
- [ ] Contribute to open-source medical AI development

## Contributing
If you experiment with these tools and discover effective workflows, please share your findings! This is a collaborative exploration of accessible medical AI.

## Related Projects
- **Every Cure** - Professional drug repurposing platform
- **Open Targets** - Open-source drug-disease associations
- **Bio-LLM projects** - Various open-source medical language models

---

*This project is inspired by the need for accessible medical research tools and the potential of AI to democratize drug discovery and repurposing research.*
