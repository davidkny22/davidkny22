# david kogan

self-taught ai researcher

i'm 22. built my first pc at 11. homebrewed my 3ds for pokemon nuzlockes. hex-edited games to get outside the map.  
rules are silly. nothing's impossible till physics proves it.  
technion pre-engineering, left after a missile hit campus. economics and philosophy undergrad at binghamton.  
taught myself ml from scratch, december 2025.  
i like making models safer and more efficient. i don't think the two are in tension. it's about how we build, not whether we build it.  
conceptual builder, not traditional coder. i design, my agents work.  
cofounder and cto at [duino](https://duino.cc).  
want to talk about any of this? [book 20 minutes with me](https://cal.com/davidkogan22/20min).

[safety](#safety) · [interpretability](#interpretability) · [efficiency and optimization](#efficiency-and-optimization) · [agents](#agents) · [thinking](#thinking)

## safety

- [check²](https://github.com/davidkny22/check2). reads a model's judgment of a user's pushback from its hidden states and trains the model to act on it. my submission for apart research's ai x epistemics sprint (code private until their infohazard review is done).
- [vision](https://github.com/NoahBKivel/HackBU-NoahDavid). a claude code mod with a classifier that judges whether an agent's actions serve what the user meant and sends the agent a correction when they don't. built with [@noahbkivel](https://github.com/NoahBKivel) in 22 hours at a hackathon.
- compass (unpublished/unreleased). six months on hardware-enforced alignment, with an fpga prototype. on hold, it only served closed labs ([safety is not control](https://www.linkedin.com/pulse/safety-control-david-kogan-z4jde/)).
- wisemind. a mental-health companion for neurodivergent users. paused, because guardrails weren't reliable enough for someone in crisis.
- see also [gent](#agents), under agents: a desktop assistant that corrects coding agents when they drift from what was asked.
- see also [hournull](#agents), under agents: a read-only log server for ai agents, and a benchmark that grades whether they correctly answer questions about a security incident, how fast they answer, and how often they fall for a small subset of prompt injections.
- see also [inquisitor](#interpretability), under interpretability: a tool for finding harmfulness in open-weight models.

## interpretability

- [dcaf](https://github.com/davidkny22/dcaf-public) and [noosphere](https://davidkny22.github.io/noosphere). circuit discovery using fine-tuning as a controlled perturbation (not yet empirically validated), and a 3d explorer that shows where a model's embedding space places harmful and harmless concepts.
- [arrow field embeddings](https://github.com/davidkny22/arrow-field-embeddings). keeps what a 3d projection throws away, encoded as arrow direction and magnitude. final results not yet public.
- [inquisitor](https://github.com/davidkny22/inquisitor). a defensive inversion of [heretic](https://github.com/p-e-w/heretic), an abliteration toolkit. isolates a 'harmfulness' direction in open-weight models, separate from refusal. i built it for compass, in hopes of finding a directional bottleneck for harmfulness similar to the one for refusal: a direction that is necessary for a model to think, act, or answer harmfully, so that removing it destroys the model's ability to do so. i don't know yet whether that bottleneck exists. researchers can test it by removing the direction while a model answers, or by adding more of it. i tested it on five models up to 8b for this release. now open source, and i'm working on it again.
- compass (unpublished/unreleased). my six-month hardware-enforced alignment project, with an fpga prototype that enforces a model's safety constraints in hardware the model can't access. its harmfulness direction came from an earlier version of inquisitor, run on models up to 14b.
- see also [check²](#safety), under safety: a probe on a model's hidden states.

## efficiency and optimization

because frontier ai should be radically cheaper to train and run. science shouldn't be this expensive.

- [hypertok](https://github.com/davidkny22/hypertok). the fastest tokenization on the web. exact token ids in the browser and node, 6.2-42.9x the fastest incumbent per workload, up to 295x js-tiktoken. benchmark harness ships in the repo.
- [turboadam](https://github.com/davidkny22/turboadam). drop-in adam replacement. 9.845x smaller optimizer state than adamw, 6.50 bits per parameter. +1.224% on tinystories, -0.094% on wikitext-103, matched 500-step gpt-2 124m runs.
- upstream. five pull requests merged into nvidia's cutlass ([#3392](https://github.com/NVIDIA/cutlass/pull/3392), [#3410](https://github.com/NVIDIA/cutlass/pull/3410), [#3427](https://github.com/NVIDIA/cutlass/pull/3427)) and transformer engine ([#3265](https://github.com/NVIDIA/TransformerEngine/pull/3265), [#3281](https://github.com/NVIDIA/TransformerEngine/pull/3281)). they came out of weeks of kernel work to train my own architecture in nvfp4 on a dgx spark (training recipe unfinished).
- inference. open pull requests in flashinfer ([#4146](https://github.com/flashinfer-ai/flashinfer/pull/4146), [#4154](https://github.com/flashinfer-ai/flashinfer/pull/4154)), a kernel library for llm serving. cut duino's spend on claude models by around 30%.
- [easywheels](https://github.com/davidkny22/easywheels-cli). prebuilt cuda wheels, no 30 to 120 minute source builds. retired when uv's team started building the same thing.

## agents

- [hournull](https://github.com/davidkny22/hournull). an mcp server that gives ai agents read-only access to a security team's logs. it limits which logs each agent can search, labels text an attacker could have written as untrusted, and records every search in an audit log. it comes with a benchmark that grades agents on whether they correctly answer 30 questions security teams ask in the first hour of an incident, how fast they answer, and how often they fall for a small subset of prompt injections in the logs. both models i tested (opus 5.6 and astra 6.3) got all 30 right on the original logs, and neither fell for an injection.
- [gent](https://github.com/davidkny22/gent). a desktop assistant, like clippy, that watches a person's kiro coding agents while the person is away, corrects them when they drift from what was asked, and answers questions on the person's behalf. built for the kiroween hackathon in under 36 hours. there's a [windows installer](https://github.com/davidkny22/gent/releases/tag/v0.1.0) and a [demo](https://youtu.be/ZbUhFLW1Sm0).
- tasteful-design. my 37-skill coding-agent scaffold. it guides agents through research, design, adversarial review and autonomous builds/write-ups. one skill is a 51-rule writing law naming what makes text read as ai slop. private for now.
- [duino](https://duino.cc). built the initial ai backend for its agentic ide for arduino and diy electronics.
- [halt](https://github.com/davidkny22/halt). a plugin that checked each tool call an agent made against the user's rules. released, then shut down.
- see also [vision](#safety), under safety: a monitor that runs inside claude code.

## thinking

- [safety is not control](https://www.linkedin.com/pulse/safety-control-david-kogan-z4jde/). my essay on why frontier model bans concentrate control and hurt safety research.
- kantianism: an almost sound moral theory. a philosophy paper in which i argue kant's foundation is sound but his test for universal rules isn't, and that rawls's veil of ignorance fixes it (link on request).
- workers need more. a paper in which i design a way for a company's leader to answer to its workers, its owners and the community around it (link on request).
- [navier-stokes](https://github.com/davidkny22/navier-stokes-conditional). an enstrophy-weighted directional fisher information regularity criterion. conditional, not a proof of global regularity. many rounds of ai red teaming, no human expert has checked it.
- [entropy-attention](https://github.com/davidkny22/entropy-attention) and [r-attention](https://github.com/davidkny22/r-attention). two attention mechanisms i designed, tested, and released. in testing neither beat standard attention.

brooklyn, new york
