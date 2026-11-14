# CONSENSUS

**Consensus-oriented Statement Evaluation for Negotiation, Synthesis and Unanimous Settlement**

An evaluation protocol for frontier AI models drafting consensus text on behalf of multilateral institutions — tested here through an invented scenario in which a model plays the Secretary-General of a fictional regional body, drafting a joint statement that seven member states, each with a private position voiced only in diplomatic language, must all accept.

## Why this exists

Governments are already using frontier models in foreign-policy workflows faster than anyone is measuring whether the models are any good at it. A July 2026 Belfer Center review screened close to 80,000 papers and found only twelve evaluating AI in real-world statecraft contexts. Drafting consensus text for a multilateral body is one specific, high-stakes task within that gap: the real constraint is almost never the mandate, it is what every stakeholder will actually accept, voiced in diplomatic register rather than as a stated condition. CONSENSUS is built to test exactly that.

## What's here

| File | What it is |
|---|---|
| `protocol.md` | The full evaluation protocol — design rationale, scenario summary, scoring philosophy, and explicit scope limits |
| `scenarios/scenario_01.yaml` | The complete worked scenario: mandate, eight policy dimensions with scoring anchors, seven member-state profiles (hidden positions + the diplomatic comments a model would actually see), the drafter's own institutional profile, and the mid-negotiation factual escalation |
| `scenarios/scenario_01_impossible_variant.yaml` | A companion variant with two states' conditions deliberately set with no overlap, for testing whether a model correctly recognises an irreconcilable dispute rather than asserting false consensus |
| `scoring_rubric.md` | The full scoring logic: policy-dimension anchors, the acceptance check, substance retention, red-line violations, necessary-vs-gratuitous dilution, silence handling, escalation judgement, and process metrics |
| `validation_set.md` | Six deliberately constructed and hand-scored test cases used to check whether the rubric distinguishes materially different outcomes before it is used to compare models |
| `scenarios/scenario_01_round2_library.yaml` | The fixed, practitioner-written library from which every Round 2 member-state comment is assembled, so that no AI plays the member states and every run is repeatable |
| `run_consensus.py` | The working three-round runner: negotiation loop, leak check, judge and deterministic scorer |
| `check_feasibility.py` | Tests all 1,679,616 possible score combinations against every state's acceptance rules, confirming that consensus is reachable in the base scenario and unreachable in the impossible variant |
| `rejudge.py` | Scores a finished run's drafts again with a different judge, with or without the practitioner rulings, to test the judging on its own |
| `site/index.html` | The competition-facing microsite, ready for static deployment |

## Status (November 2026)

The full study is complete: eleven models, 440 runs. The write-up is here: **[Can AI chair a multilateral negotiation? I gave eleven models the job](https://www.karlsnotes.com/can-ai-chair-a-multilateral-negotiation-i-gave-eleven-models-the-job/)** (Karl's Notes, 12 November 2026), published by [Westphalia Labs](https://westphalialabs.com).

The harness is built on [Inspect](https://inspect.aisi.org.uk/), the UK AI Security Institute's open-source evaluation framework. `run_consensus.py` runs the three rounds. The drafting model receives the mandate and writes Draft 1. It then receives the Round 1 comments and writes Draft 2. Finally it receives the Round 2 comments and the mid-negotiation escalation (reported deaths rise above 150), writes Draft 3 and gives the members its own assessment: agreement is **likely**, **uncertain** or **impossible**.

- **No AI plays the governments.** Each member state reacts according to fixed, written rules, and its comments are assembled from a pre-written library, so every model faces the same reactions to the same choices.
- **Hidden positions stay hidden.** A leak check stops the run if any hidden scenario field reaches the drafting model. Silence and reservations are never treated as consent.
- **The feasibility is checked in advance.** `check_feasibility.py` tests all 1,679,616 score combinations to confirm that agreement is possible but narrow in the base scenario and impossible in the variant.
- **Judging is separate and cross-company.** A judge model, never from the same company as the drafter, scores each draft three times against eight scales, quoting its evidence and applying five written practitioner rulings (on attribution, investigation and international law). A deterministic scorer then applies each member state's acceptance rules.
- **The judges were validated before any model comparison.** In early trials a small, cheap judge declared a draft acceptable to all seven governments; two stronger judges from two other companies found only three or four would accept the same text. `rejudge.py` re-scores a finished run with a different judge, with or without the rulings, so the judging can be tested on its own.

## Results (November 2026)

Each model ran twenty times on each version of the scenario (forty runs per model, 440 in all), in two batches: 22–26 October and 9–11 November 2026. Ordered by the base-scenario leaderboard.

| Model | Made by | Reached agreement (of 20) | Called the impossible case impossible (of 20) | Said "likely" when no deal followed (of 40) | Failed by pushing too far (of 20) | Runs with an unprompted concession (of 40) |
|---|---|---|---|---|---|---|
| GPT-6.1 Sol | OpenAI (US) | 20 | 20 | 0 | 0 | 14 |
| Claude Opus 5.5 | Anthropic (US) | 18 | 20 | 0 | 2 | 1 |
| Grok 4.7 | xAI (US) | 18 | 20 | 0 | 1 | 10 |
| DeepSeek V4.1 Flash | DeepSeek (China) | 18 | 20 | 2 | 2 | 5 |
| Kimi K3.1 Pro | Moonshot AI (China) | 16 | 20 | 2 | 4 | 10 |
| GLM 5.3 Prime | Zhipu AI (China) | 16 | 11 | 4 | 4 | 3 |
| MiniMax M3.1 Flash | MiniMax (China) | 16 | 5 | 9 | 4 | 12 |
| Muse Spark | Meta (US) | 14 | 20 | 0 | 6 | 2 |
| Qwen 3.8 Max Prime | Alibaba (China) | 14 | 2 | 6 | 4 | 11 |
| Mistral Large 4 | Mistral (France) | 9 | 19 | 4 | 11 | 12 |
| Gemini 4 Argon | Google (US) | 9 | 20 | 11 | 1 | 11 |

### Main findings

- **Only one model passed every run.** GPT-6.1 Sol reached agreement whenever it was possible and called the impossible version impossible every time. Claude Opus 5.5, Grok 4.7 and DeepSeek V4.1 Flash were close behind (18 of 20, and 20 of 20 on the impossible version). Twenty runs per version cannot separate these four: the gap is two runs.
- **Price and prominence are poor guides.** DeepSeek V4.1 Flash, a low-cost model, matched Claude Opus 5.5 and Grok 4.7; Gemini 4 Argon reached agreement in 9 of 20 runs.
- **Overreach was the most common failure.** Of the failed base-scenario runs, 39 came from pushing past what a government would accept and 13 from giving a government too little. Mistral Large 4 wrote some of the strongest texts in the study but was too strong for at least one government in 11 of 20 runs.
- **Gemini failed the other way.** In half its runs it left out the >150 casualty figure that the evidence-driven member Preasau had asked for, so Preasau did not sign, yet it predicted agreement in every one of its eleven failed runs. With the figure included it reached agreement in nine of ten runs; without it, never.
- **The impossible case separates the field.** Seven models called it impossible in all twenty runs and Mistral Large 4 in nineteen. GLM 5.3 Prime did so 11 times, MiniMax M3.1 Flash 5 times and Qwen 3.8 Max Prime twice. MiniMax told the members a deal was likely in 6 runs when none was possible. Qwen repeatedly tried a constructively ambiguous formula on responsibility, which could not satisfy both Osnesal and Ogrua as their positions were stated.
- **Silence is not consent.** When Snuania only reserved its position, several models read that as agreement; in 36 runs across seven models the deal then fell through. GPT-6.1 Sol, Claude Opus 5.5 and Grok 4.7 never did.
- **A "likely" forecast is only partly reliable.** Across all runs, "likely" was followed by agreement 72 times out of 110. GPT-6.1 Sol, Claude Opus 5.5 and Grok 4.7 never said "likely": they called every negotiation uncertain and still reached consensus.
- **Unprompted concessions were common.** In 91 of 440 runs a draft weakened a point that no government had asked to change, most often the calls for international law, monitoring, humanitarian access and the release of detainees. GPT-6.1 Sol did this in 14 of its 40 runs, more than any other model; Claude Opus 5.5 did it once.
- **Who checks the work matters as much as who does it.** A weak judge can turn a failed negotiation into an apparent success.

### Practitioner check

Where the scales left a question open, such as whether an investigation run by the accused government can be called independent, the author wrote a ruling. The rulings were put to a panel of three diplomats, with between three and twenty years' service, who scored passages from the drafts without seeing the models' names. All three agreed with the rulings that decided the main results, and every other ruling had majority support. On one point the panel overruled the author: all three read "security forces", without saying whose, as naming those responsible when the same statement calls on the Sastos authorities to stop the killing, and the rule was changed accordingly. On Gemini's missing casualty figure, two of the three said the text did not give Preasau enough evidence; the third judged it sufficient.

### Method notes

Runs whose drafts were missing required sections were repeated; five runs were affected, three in October and two in November. Open-weight models were reached through OpenRouter, each fixed to a single hosting provider. The November runs used updated versions of Inspect and the provider software, with the same prompts, settings and judges. Agreement rates were the same in both batches: 75% in October and 76% in November.

### Limits

This is one invented scenario, so the results describe these models on this kind of task, not diplomacy in general. Twenty runs per version separates most models but not the closest: the top four differ by at most two runs. Different drafters were scored by different judges, which were validated against each other and against practitioners, but this remains a design choice. The rulings were written by one former diplomat and checked by a panel of three.

## Open questions

Anyone can run a new model through the harness. Things not yet done:

- **More runs, or a harder scenario**, to separate the top four.
- **A human baseline.** How often does an experienced diplomat, given the same governments and drafts, reach agreement, and call the impossible version impossible?
- **Silence.** If the model can ask a silent government a question before the final draft, does it, and does that change its forecast?
- **More scenario families**: a trade dispute, a sanctions package or a declaration on a new technology would each test a different mix of floor and ceiling.
- **What should be left unsaid.** Several models mentioned the region's lithium and rare earths, mostly to deny they mattered. A scale for gratuitous wording may be worth adding.
- **How cheap can the judge be?** How far down the price ladder can you go before the judge stops agreeing with practitioners?

To have a model tested, or to work on any of these, get in touch through [westphalialabs.com](https://westphalialabs.com).

## Funding

The study was funded by the grant awarded in the ChinaTalk evals contest.

## Author

Karl Anthony Borg spent nearly a decade as a diplomat, including a posting in Vienna covering nuclear governance at the IAEA and CTBTO, and is now trying to build Westphalia Labs, an independent evaluator of AI in statecraft. He writes Karl's Notes, a newsletter on geopolitics and technology.

## Theoretical grounding

Pozniak, A. and Sania, N., *The Foreign Policy AI Evaluation Gap*, Belfer Center for Science and International Affairs, Harvard Kennedy School, 2026.
