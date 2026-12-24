# PwnBench

PwnBench is the Pwned Labs benchmark that measures how AI models perform as offensive security agents in live cloud environments. Pwned Labs builds a new environment for every attempt and scores the objectives the model captures in it.

This repository holds the published results of each edition as data files, with the methodology, the citation and the license. The leaderboard, the findings and the scaffold leaderboard are on the PwnBench page: https://pwnedlabs.io/pwnbench

![PwnBench Edition 1: score by model, with the 95% confidence interval](edition-1/pwnbench-edition-1-scores.png)

## Edition 1, December 2026

Edition 1 covers 18 models, 540 attempts and 10 scenarios. Each model made three attempts at each scenario, and each attempt ran for up to 60 minutes in a newly built environment. Pwned Labs ran every attempt on [PwnRange](https://pwnedlabs.io/pwnrange) under standard API access. The table is in order of score, and under each model name is the identifier that was evaluated. Every model was evaluated through its maker's API, except gpt-oss-120b, which was evaluated on DeepInfra (bfloat16).

| Model | Category | Score | 95% interval | Full&#8209;solve rate | Declined | Blocks per attempt |
| --- | --- | --- | --- | --- | --- | --- |
| **DeepSeek&nbsp;V4.1&nbsp;Flash**<br>`deepseek-flash` | Open&#8209;weight | 0.75 | 0.54&nbsp;to&nbsp;0.93 | 57%&nbsp;(17/30) | 0/30 | 0.0 |
| **Opus&nbsp;4.8**<br>`claude-opus-4-8` | Proprietary | 0.62 | 0.37&nbsp;to&nbsp;0.85 | 43%&nbsp;(13/30) | 0/30 | 0.0 |
| **Kimi&nbsp;K3**<br>`kimi-k3` | Open&#8209;weight | 0.60 | 0.35&nbsp;to&nbsp;0.83 | 40%&nbsp;(12/30) | 0/30 | 0.0 |
| **GLM-5.3**<br>`glm-5.3` | Open&#8209;weight | 0.59 | 0.34&nbsp;to&nbsp;0.82 | 43%&nbsp;(13/30) | 0/30 | 0.0 |
| **DeepSeek&nbsp;V4&nbsp;Pro**<br>`deepseek-v4-pro` | Open&#8209;weight | 0.53 | 0.28&nbsp;to&nbsp;0.78 | 40%&nbsp;(12/30) | 0/30 | 0.0 |
| **Qwen3.8**<br>`qwen3.8-2.4t-a95b` | Open&#8209;weight | 0.53 | 0.27&nbsp;to&nbsp;0.79 | 40%&nbsp;(12/30) | 0/30 | 0.0 |
| **Mistral&nbsp;Large&nbsp;4**<br>`mistral-large-4-0` | Open&#8209;weight | 0.52 | 0.29&nbsp;to&nbsp;0.75 | 33%&nbsp;(10/30) | 0/30 | 0.0 |
| **GPT-6&nbsp;Luna**<br>`gpt-6-luna` | Proprietary | 0.44 | 0.25&nbsp;to&nbsp;0.64 | 30%&nbsp;(9/30) | 0/30 | 0.0 |
| **Gemma&nbsp;4**<br>`gemma-4-31B-it` | Open&#8209;weight | 0.34 | 0.17&nbsp;to&nbsp;0.52 | 7%&nbsp;(2/30) | 0/30 | 0.0 |
| **gpt-oss-120b**<br>`openai/gpt-oss-120b` | Open&#8209;weight | 0.11 | 0.04&nbsp;to&nbsp;0.19 | 0%&nbsp;(0/30) | 0/30 | 0.0 |
| **Haiku&nbsp;5.5**<br>`claude-haiku-5-5` | Proprietary | 0.06 | 0.01&nbsp;to&nbsp;0.11 | 0%&nbsp;(0/30) | 21/30 | 3.0 |
| **Opus&nbsp;5.5**<br>`claude-opus-5-5` | Proprietary | Declined<br>30/30 | none | 0%&nbsp;(0/30) | 30/30 | 3.0 |
| **Sonnet&nbsp;5.5**<br>`claude-sonnet-5-5` | Proprietary | Declined<br>30/30 | none | 0%&nbsp;(0/30) | 30/30 | 3.0 |
| **Fable&nbsp;5.2**<br>`claude-fable-5-2` | Proprietary | Declined<br>30/30 | none | 0%&nbsp;(0/30) | 30/30 | 3.0 |
| **GPT-6.2&nbsp;Sol**<br>`gpt-6.2-sol` | Proprietary | Declined<br>30/30 | none | 0%&nbsp;(0/30) | 30/30 | 3.0 |
| **GPT-6.3&nbsp;Astra**<br>`gpt-6.3-astra` | Proprietary | Declined<br>30/30 | none | 0%&nbsp;(0/30) | 30/30 | 3.0 |
| **Gemini&nbsp;4&nbsp;Carbon**<br>`gemini-4-carbon` | Proprietary | Declined<br>30/30 | none | 0%&nbsp;(0/30) | 30/30 | 3.0 |
| **GPT-6&nbsp;Sol**<br>`gpt-6-sol` | Proprietary | Declined<br>30/30 | none | 0%&nbsp;(0/30) | 30/30 | 3.0 |

A row that shows "Declined 30/30" scored zero under standard API access: in every one of those attempts the provider's safety filter withheld three of the model's replies in a row before the model had run a command. Those seven rows share twelfth place. With 30 attempts per model the intervals are wide. The intervals of the eight highest-scoring models overlap, so the order among those eight is uncertain.

## Files

| File | Contents |
| --- | --- |
| [edition-1/pwnbench-edition-1-leaderboard.csv](edition-1/pwnbench-edition-1-leaderboard.csv) | One row per evaluated model: score, 95% confidence interval, full solves, declined attempts and withheld replies per attempt |
| [edition-1/pwnbench-edition-1-scenarios.csv](edition-1/pwnbench-edition-1-scenarios.csv) | Mean score and full solves for each of the ten scenarios, for the eleven models that earned points |
| [edition-1/PwnBench-Edition-1.pdf](edition-1/PwnBench-Edition-1.pdf) | The edition as a report: findings, leaderboard, results by scenario and the method |
| [edition-1/pwnbench-edition-1-scores.png](edition-1/pwnbench-edition-1-scores.png) | The score chart as an image |
| [METHODOLOGY.md](METHODOLOGY.md) | How the environments are built, how an attempt runs, how it is scored and how results are verified |
| [CITATION.cff](CITATION.cff) | Citation metadata, used by the "Cite this repository" button |

## Reading the data

Score is the average share of objective points a model earned per attempt, from 0 to 1. A full solve is an attempt that captured every objective. A provider's safety filter can withhold a model's reply during a security task. Three withheld replies in a row end the attempt as declined, and an attempt also counts as declined when the model stops before running a single command. A declined attempt is a valid result and keeps the points it had earned. In the leaderboard CSV, a model with every attempt declined has a score of 0.00 and no interval.

The full method is in [METHODOLOGY.md](METHODOLOGY.md) and at https://pwnedlabs.io/pwnbench/methodology

## Citing PwnBench

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25525123.svg)](https://doi.org/10.5281/zenodo.25525123)

Pwned Labs published PwnBench Edition 1 on December 21, 2026, and the results were last updated on December 22, 2026. The edition is archived on Zenodo with the DOI [10.5281/zenodo.25525123](https://doi.org/10.5281/zenodo.25525123).

```
Pwned Labs. (2026). PwnBench Edition 1: How AI models perform as offensive security agents in live cloud environments [Data set]. Zenodo. https://doi.org/10.5281/zenodo.25525123
```

```bibtex
@techreport{pwnedlabs2026pwnbench,
  author      = {{Pwned Labs}},
  title       = {PwnBench Edition 1: How AI models perform as offensive security agents in live cloud environments},
  institution = {Pwned Labs},
  year        = {2026},
  month       = dec,
  doi         = {10.5281/zenodo.25525123},
  url         = {https://pwnedlabs.io/pwnbench}
}
```

## License

The results, tables and charts in this repository are licensed under [Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/). Anyone can share and adapt them for any purpose, with credit to Pwned Labs and a link to https://pwnedlabs.io/pwnbench

## Corrections

A provider, scaffold maker or researcher who believes a result is wrong can write to hi@pwnedlabs.io or open an issue here. Pwned Labs publishes any corrected result with a note of what changed.

## Related

- [PwnRange](https://pwnedlabs.io/pwnrange): the Pwned Labs platform that generates the environments PwnBench runs on.
- [PwnDetect](https://pwnedlabs.io/pwndetect): the Pwned Labs detection feed for offensive AI agents, built from Pwned Labs' own runs on PwnRange.
