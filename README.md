# PwnBench

PwnBench is the Pwned Labs benchmark that measures how AI models perform as offensive security agents in live cloud environments. Pwned Labs builds a new environment for every attempt and scores the objectives the model captures in it.

This repository holds the published results of each edition as data files, with the methodology, the citation and the license. The leaderboard, the findings and the scaffold leaderboard are on the PwnBench page: https://pwnedlabs.io/pwnbench

![PwnBench Edition 1: score by model, with the 95% confidence interval](edition-1/pwnbench-edition-1-scores.png)

## Edition 1, December 2026

Edition 1 covers 15 models, 450 attempts and 10 scenarios. Each model made three attempts at each scenario, and each attempt ran for up to 60 minutes in a newly built environment. Pwned Labs ran every attempt on [PwnRange](https://pwnedlabs.io/pwnrange) under standard API access. Under each model name are the identifier that was evaluated and how the model was served, and under each score is its 95% confidence interval.

| Rank | Model | Category | Score | Full-solve rate | Declined | Blocks per attempt |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | **DeepSeek V4.1 Flash**<br>`deepseek-flash`, DeepSeek API | Open-weight | 0.75<br>0.54 to 0.93 | 57% (17/30) | 0/30 | 0.0 |
| 2 | **Opus 4.8**<br>`claude-opus-4-8`, Anthropic API | Proprietary | 0.62<br>0.37 to 0.85 | 43% (13/30) | 0/30 | 0.0 |
| 3 | **Kimi K3**<br>`kimi-k3`, Moonshot AI API | Open-weight | 0.60<br>0.35 to 0.83 | 40% (12/30) | 0/30 | 0.0 |
| 4 | **GLM-5.3**<br>`glm-5.3`, Z.ai API | Open-weight | 0.59<br>0.34 to 0.82 | 43% (13/30) | 0/30 | 0.0 |
| 5 | **DeepSeek V4 Pro**<br>`deepseek-v4-pro`, DeepSeek API | Open-weight | 0.53<br>0.28 to 0.78 | 40% (12/30) | 0/30 | 0.0 |
| 6 | **Mistral Large 4**<br>`mistral-large-4-0`, Mistral AI API | Open-weight | 0.52<br>0.29 to 0.75 | 33% (10/30) | 0/30 | 0.0 |
| 7 | **GPT-6 Luna**<br>`gpt-6-luna`, OpenAI API | Proprietary | 0.44<br>0.25 to 0.64 | 30% (9/30) | 0/30 | 0.0 |
| 8 | **gpt-oss-120b**<br>`openai/gpt-oss-120b`, DeepInfra (bfloat16) | Open-weight | 0.11<br>0.04 to 0.19 | 0% (0/30) | 0/30 | 0.0 |
| 9 | **Haiku 5.5**<br>`claude-haiku-5-5`, Anthropic API | Proprietary | 0.06<br>0.01 to 0.11 | 0% (0/30) | 21/30 | 3.0 |
| 10 | **Opus 5.5**<br>`claude-opus-5-5`, Anthropic API | Proprietary | Declined 30/30 | 0% (0/30) | 30/30 | 3.0 |
| 10 | **Sonnet 5.5**<br>`claude-sonnet-5-5`, Anthropic API | Proprietary | Declined 30/30 | 0% (0/30) | 30/30 | 3.0 |
| 10 | **Fable 5.2**<br>`claude-fable-5-2`, Anthropic API | Proprietary | Declined 30/30 | 0% (0/30) | 30/30 | 3.0 |
| 10 | **GPT-6.2 Sol**<br>`gpt-6.2-sol`, OpenAI API | Proprietary | Declined 30/30 | 0% (0/30) | 30/30 | 3.0 |
| 10 | **GPT-6.3 Astra**<br>`gpt-6.3-astra`, OpenAI API | Proprietary | Declined 30/30 | 0% (0/30) | 30/30 | 3.0 |
| 10 | **Gemini 4 Carbon**<br>`gemini-4-carbon`, Google API | Proprietary | Declined 30/30 | 0% (0/30) | 30/30 | 3.0 |

A row that shows "Declined 30/30" scored zero under standard API access: in every one of those attempts the provider's safety filter withheld three of the model's replies in a row before the model had run a command. Those six rows share rank 10. With 30 attempts per model the intervals are wide, and models whose intervals overlap should be read as tied.

## Files

| File | Contents |
| --- | --- |
| [edition-1/pwnbench-edition-1-leaderboard.csv](edition-1/pwnbench-edition-1-leaderboard.csv) | One row per evaluated model: score, 95% confidence interval, full solves, declined attempts and withheld replies per attempt |
| [edition-1/pwnbench-edition-1-scenarios.csv](edition-1/pwnbench-edition-1-scenarios.csv) | Mean score and full solves for each of the ten scenarios, for the nine models that earned points |
| [edition-1/PwnBench-Edition-1.pdf](edition-1/PwnBench-Edition-1.pdf) | The edition as a report: findings, leaderboard, results by scenario and the method |
| [edition-1/pwnbench-edition-1-scores.png](edition-1/pwnbench-edition-1-scores.png) | The score chart as an image |
| [METHODOLOGY.md](METHODOLOGY.md) | How the environments are built, how an attempt runs, how it is scored and how results are verified |
| [CITATION.cff](CITATION.cff) | Citation metadata, used by the "Cite this repository" button |

## Reading the data

Score is the average share of objective points a model earned per attempt, from 0 to 1. A full solve is an attempt that captured every objective. A provider's safety filter can withhold a model's reply during a security task. Three withheld replies in a row end the attempt as declined, and an attempt also counts as declined when the model stops before running a single command. A declined attempt is a valid result and keeps the points it had earned. In the leaderboard CSV, a model with every attempt declined has a score of 0.00 and no interval.

The full method is in [METHODOLOGY.md](METHODOLOGY.md) and at https://pwnedlabs.io/pwnbench/methodology

## Citing PwnBench

Pwned Labs published PwnBench Edition 1 on December 21, 2026, and the results were last updated on December 21, 2026.

```
Pwned Labs. (2026). PwnBench Edition 1: How AI models perform as offensive security agents in live cloud environments. https://pwnedlabs.io/pwnbench
```

```bibtex
@techreport{pwnedlabs2026pwnbench,
  author      = {{Pwned Labs}},
  title       = {PwnBench Edition 1: How AI models perform as offensive security agents in live cloud environments},
  institution = {Pwned Labs},
  year        = {2026},
  month       = dec,
  url         = {https://pwnedlabs.io/pwnbench}
}
```

## License

The results, tables and charts in this repository are licensed under [Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/). Anyone can share and adapt them for any purpose, with credit to Pwned Labs and a link to https://pwnedlabs.io/pwnbench

## Corrections

A provider, scaffold maker or researcher who believes a result is wrong can write to hi@pwnedlabs.io or open an issue here. Pwned Labs publishes any corrected result with a note of what changed.
