# AuthBench

**Do free AI models approve what the notes don't support?**

AuthBench is a preregistered benchmark of zero-cost AI for GLP-1 prior authorization: 299 published case notes, a 17-check rulebook, and 18 pipelines, from hand-written rules to eight free large language models.

**Read the research page:** https://abhisat16.github.io/authbench/

| | |
|---|---|
| Authors | Abhijeet Satapathy, Vinay R Srihari |
| Affiliation | Institute of Health Management Research (IIHMR), Bangalore |
| Version | Manuscript 3.1, December 2026 |
| Status | Working paper, not yet peer-reviewed |
| Preregistration | [OSF, doi:10.17605/OSF.IO/6M52Z](https://osf.io/6m52z) |
| Paper | medRxiv preprint, to come |

## Key findings

- Free rule-based NLP (medspaCy) was as accurate as the best free LLMs (92.7% per-check accuracy vs 92.5% for gpt-oss-20b).
- Rules made the fewest unsupported approvals of any tool that approves (2.7% of 301 decisions).
- Most LLM approval errors were *gap-filling*: treating an undocumented metformin trial as met, despite an explicit instruction never to assume missing facts.
- Medical fine-tuned models scored below a trivial predictor and invented about two in five evidence quotes.

## Data

Notes come from public, de-identified case texts (PMC-Patients, CC BY-NC-SA 4.0; MTSamples). Note text is not redistributed here. Labels, pipeline outputs and analysis code will be released with the preprint.

## Citation

```
Satapathy A, Srihari VR. AuthBench: free large language models and rule-based natural language processing for GLP-1 prior authorization. Working paper, IIHMR Bangalore; 2026. Preregistration: doi:10.17605/OSF.IO/6M52Z
```

## Contact

[Abhijeet Satapathy on LinkedIn](https://www.linkedin.com/in/abhijeetsat/) · [Portfolio](https://abhisat16.github.io/)
