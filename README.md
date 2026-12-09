# Detecting Forged Transcripts with AI Without Disadvantaging Students

**Course:** 67-341 Generative AI & Governance, Carnegie Mellon University in Qatar (Fall 2026)
**Team:** Ruba Baddad · Shahd Abu Alhasan

## Overview

Universities are under pressure to use large language models (LLMs) to detect forged transcripts. But these models can misread unfamiliar education systems and wrongly accuse genuine students. This project asks:

> When AI checks secondary-school transcripts for forgery, does it wrongly flag genuine students from some countries more than others?

We compared rule-based checkers, a plain LLM and three alignment techniques against a **responsible multi-agent system**. In this system, LLM agents propose claims, deterministic tools verify them, an Oversight agent applies nine numbered policies, and a human makes every final decision.

## Dataset

- **2,400 fully synthetic transcripts** from 8 countries in 4 scripts (no real documents or personal data)
- **Seen countries:** United States, Nigeria, Qatar, Morocco, China
- **Held-out countries:** Germany, France, Egypt (never used during design, to test fairness on unfamiliar systems)
- Grading rules come from official and expert sources
- Each transcript is genuine, unusual-but-genuine, or forged in a known way (8 forgery types). It is rendered as a PDF and converted back to text, as a real screening system would receive it.

## Systems compared

| System | Description |
| --- | --- |
| Rule-based checkers | Strict and tolerant deterministic checks |
| Plain LLM | GPT-5.4-nano asked for a verdict |
| Principle-based prompt | Flags allowed only for a specific, checkable contradiction |
| RAG | Country reference notes added to the prompt |
| Fine-tuning | Qwen2.5-1.5B fine-tuned with LoRA |
| **Responsible system** | Document Checker and Registrar agents, tool verification (calculator, school registry, simulated registrar) and an Oversight agent with 9 policies; a human makes every final decision |

## Key results (1,200 unseen transcripts)

| System | Recall | Precision | Wrongful flag rate (FPR) | FPR gap across countries |
| --- | --- | --- | --- | --- |
| Plain LLM | 92.7% | 49.0% | 84.4% | 37.5 pts |
| Principles + RAG | 44.6% | 87.7% | 5.5% | 13.8 pts |
| Rules (tolerant) | 93.6% | 94.1% | 5.2% | 13.8 pts |
| **Responsible system** | **86.3%** | **99.6%** | **0.3%** | **1.3 pts** |

- The plain LLM wrongly flagged **84%** of genuine students. The responsible system flagged **0.3%** and caught **86.3%** of forgeries.
- The responsible system passed both pre-registered fairness criteria, and narrowly missed the recall target.
- The remaining unfairness came from slow-responding schools rather than the model. This informed our 13 policy guidelines.

## My contribution (Shahd)

- Designed the synthetic dataset and the country profiles
- Built the alignment techniques (principle-based prompt and RAG)
- Ran the final evaluation on fresh data
- Led the final presentation and poster

## Running the notebook

The notebook needs an OpenAI API key stored in Colab Secrets as `OPENAI_API_KEY`, and a T4 GPU for the fine-tuning cells. Model outputs from our runs are saved in the notebook.

## Note on dual use

Knowledge that detects forgeries can also help create them. In line with our own policy guidelines, the forgery-generation code is kept private.
