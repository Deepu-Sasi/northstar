# NORTHSTAR: How Long Will the Power Be Out?

**Independent research project (December 2026)**

## The simple version
When a big storm knocks out the power, the first question everyone asks is "when will it come back?" Utilities often can only say "we are working on it". NORTHSTAR gives an honest answer as a **range** (for example "most likely between this and that"), not a single guess, using public data from Ontario's electricity companies.

## The problem
A single number such as "back by 6 pm" sounds sure but is often wrong. A range tells people how much to trust the estimate, which helps them decide whether to find a hotel, save their food or wait.

## What I built
A dataset made from **269 public reports** filed by **42 Ontario electricity distributors** (open data from the Ontario Energy Board), a prediction model that gives a **range** of restoration times, and a small interactive tool that runs on my own computer. It was tested on **whole storms it had never seen**, and on a forward test (trained on older events, tested on newer ones).

## Results
The score used is CRPS, which rewards a prediction range that is both accurate and appropriately narrow (lower is better).

| Comparison | What happened |
|---|---|
| NORTHSTAR versus a simple baseline that uses only the size and share of customers affected | **21% lower CRPS** on the forward test, and the 95% confidence range does not include zero |
| NORTHSTAR versus a baseline that uses each utility's own median restoration time | The gain is **statistically unclear**, and I report it that way |

**What this means:** the model is clearly better than a crude guess based only on how big the outage was. Against a utility's own typical restoration time the evidence is not strong enough yet, and I would rather say so than overstate it.

## Words explained
- **Open data:** information that the public is allowed to download and use.
- **Held-out storms:** storms kept aside during training and used only for testing.

## About the paper and code
The research paper is still a private draft and the code is kept private. I am happy to talk about the method in an interview.

## Short forms (full names)
- **CRPS:** Continuous Ranked Probability Score (a score for predicted ranges, lower is better)

## Contact
Deepu Sasi | deepusasi.ai@gmail.com | [LinkedIn](https://www.linkedin.com/in/deepu-sasi)
