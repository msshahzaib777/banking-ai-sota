# Banking AI R&D: State of the Art per Use Case

Status: Draft v0.1 | Last updated: 2026-12-17
Scope: banking use cases that need an ML model, a speech or vision model, or non-trivial agentic solution design. Context: an on-prem deployment with open-weight models, English plus Urdu, Punjabi and Pashto. Pure RPA items (EOD/SOD, salary postings, PC support) are out of scope.

## How to read these notes

Each folder is a git submodule (its own repo). Clone with `git clone --recursive`. Each has a README with the same sections:
1. Problem framing
2. State of the art (SOTA) in one paragraph
3. Recommended approach (on-prem, open-weight)
4. Papers (latest first), benchmarks and datasets
5. Case studies (bank or vendor reported)
6. Evaluation metrics for the POC
7. Risks and open questions

Source tags used in every table:
- **[V]** found and checked against search results on 2026-12-17 (title, ID, headline claim). Full text not always read; numbers are as the authors report them.
- **[F]** foundational, widely cited paper. Listed for background, not because it is the latest.
- Vendor and bank case-study numbers are self-reported unless stated. Do not present them as audited results.

Papers are linked, not copied: many publisher PDFs cannot be redistributed.

## Index

Tech: AG = agentic (LLM agent with tools), ML = machine learning, DOC = document AI, CV = computer vision, RPA = robotic process automation.

| Folder | Tech |
|---|---|
| [01-Credit-Underwriting-and-Risk-Rating](https://github.com/msshahzaib777/banking-ai-sota-01-credit-underwriting-and-risk-rating) | ML + AG + DOC |
| [02-AML-and-Realtime-Fraud](https://github.com/msshahzaib777/banking-ai-sota-02-aml-and-realtime-fraud) | ML (graph) + AG |
| [03-ATM-Cash-and-Treasury-Forecasting](https://github.com/msshahzaib777/banking-ai-sota-03-atm-cash-and-treasury-forecasting) | ML (time series) + AG |
| [04-Email-Monitoring](https://github.com/msshahzaib777/banking-ai-sota-04-email-monitoring) | AG + NLP |
| [05-NL-Report-Generation-and-Regulatory-Reporting](https://github.com/msshahzaib777/banking-ai-sota-05-nl-report-generation-and-regulatory-reporting) | AG (text-to-SQL) |
| [06-Meeting-Assistant](https://github.com/msshahzaib777/banking-ai-sota-06-meeting-assistant) | ASR + diarization + LLM |
| [07-Voice-Agents-Call-Centre-CRM](https://github.com/msshahzaib777/banking-ai-sota-07-voice-agents-call-centre-crm) | ASR + TTS + AG |
| [08-Document-AI-Onboarding-and-Loan-Docs](https://github.com/msshahzaib777/banking-ai-sota-08-document-ai-onboarding-and-loan-docs) | DOC + AG |
| [09-Reconciliation-and-Matching](https://github.com/msshahzaib777/banking-ai-sota-09-reconciliation-and-matching) | RPA + ML + AG |
| [10-Enterprise-GPT-RAG-Assistant](https://github.com/msshahzaib777/banking-ai-sota-10-enterprise-gpt-rag-assistant) | RAG + AG |
| [11-SOC-NOC-AIOps](https://github.com/msshahzaib777/banking-ai-sota-11-soc-noc-aiops) | AG + ML |
| [12-Branch-Vision-Teller-Occupancy](https://github.com/msshahzaib777/banking-ai-sota-12-branch-vision-teller-occupancy) | CV |
| [13-Face-Recognition-Attendance](https://github.com/msshahzaib777/banking-ai-sota-13-face-recognition-attendance) | CV (biometric) |
| [14-HR-Attrition-and-Performance](https://github.com/msshahzaib777/banking-ai-sota-14-hr-attrition-and-performance) | ML |
| [15-Pakistan-Banking-Context](https://github.com/msshahzaib777/banking-ai-sota-15-pakistan-banking-context) | Market and regulator context |

## Cross-cutting findings

1. **Tabular and transaction ML is not solved by LLMs.** Credit risk, fraud and attrition still favour gradient-boosted trees, graph neural networks or transaction foundation models. LLMs sit on top as investigators and narrators, not as the scorer.
2. **Time-series foundation models are now a credible baseline** (Chronos-2, TimesFM 2.5/3.0, Moirai 2.0). Use them zero-shot as the first ATM forecast, then compare against a tuned LightGBM.
3. **Urdu, Punjabi and Pashto speech is the main technical risk.** Published Whisper-small fine-tunes still show about 22% WER on Urdu broadcast and about 62% on Urdu telephone audio. Budget for in-domain fine-tuning data.
4. **Agentic SOC triage is not reliable yet.** A 2026 benchmark reports every tested agent missed at least 40% of attack-related alerts. Keep SOC agents at autonomy L1-L2 with a judge step.
5. **Document parsing has moved to small specialised VLMs** (MinerU2.5, olmOCR 2, dots.ocr). They beat general models on OmniDocBench and run on one GPU.
6. **Text-to-SQL on clean benchmarks reaches about 75-82% (BIRD)** but drops to about 17-55% on enterprise-scale schemas (Spider 2.0). Report generation needs a curated semantic layer, not raw schema access.
