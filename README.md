# david kogan

self-taught ai researcher

i'm 22. built my first pc at 11. homebrewed my 3ds for pokemon nuzlockes. hex-edited games to get outside the map.  
rules are silly. nothing's impossible till physics proves it.  
technion pre-engineering, left after a missile hit campus. economics and philosophy undergrad at binghamton.  
taught myself ml from scratch, december 2025.  
i like making models safer and more efficient. i don't think the two are in tension. it's about how we build, not how fast.  
conceptual builder, not traditional coder. i design, my agents work.  
cofounder and cto at [duino](https://duino.cc).

[safety](#safety) · [interpretability](#interpretability) · [efficiency and optimization](#efficiency-and-optimization) · [agents](#agents) · [thinking](#thinking)

## safety

- [check²](https://github.com/davidkny22/check2). reads a model's judgment of a user's pushback from its hidden states and trains the model to act on it. my submission for apart research's ai x epistemics sprint.
- [vision](https://github.com/NoahBKivel/HackBU-NoahDavid). a claude code mod that judges whether an agent's actions serve what the user meant and sends the agent a correction when they don't. built with noah kivel in 22 hours at a hackathon.
- compass. six months on hardware-enforced alignment, with an fpga prototype. on hold, it only served closed labs ([safety is not control](https://www.linkedin.com/pulse/safety-control-david-kogan-z4jde/)).
- wisemind. a mental-health companion for neurodivergent users. paused, because guardrails weren't reliable enough for someone in crisis.

## interpretability

- [dcaf](https://github.com/davidkny22/dcaf-public) and [noosphere](https://davidkny22.github.io/Noosphere). circuit discovery using fine-tuning as a controlled perturbation (not yet empirically validated), and a 3d explorer that shows where a model's embedding space places harmful and harmless concepts.
- [arrow field embeddings](https://github.com/davidkny22/arrow-field-embeddings). keeps what a 3d projection throws away, encoded as arrow direction and magnitude. final results not yet public.

## efficiency and optimization

frontier ai, radically cheaper to train and run. science shouldn't be this expensive.

- [hypertok](https://github.com/davidkny22/hypertok). the fastest tokenization on the web. exact token ids in the browser and node, 6.2-42.9x the fastest incumbent per workload, up to 295x js-tiktoken. benchmark harness ships in the repo.
- [turboadam](https://github.com/davidkny22/turboadam). drop-in adam replacement. 9.845x smaller optimizer state than adamw, 6.50 bits per parameter. +1.224% on tinystories, -0.094% on wikitext-103, matched 500-step gpt-2 124m runs.
- upstream. five pull requests merged into nvidia's cutlass ([#3392](https://github.com/NVIDIA/cutlass/pull/3392), [#3410](https://github.com/NVIDIA/cutlass/pull/3410), [#3427](https://github.com/NVIDIA/cutlass/pull/3427)) and transformer engine ([#3265](https://github.com/NVIDIA/TransformerEngine/pull/3265), [#3281](https://github.com/NVIDIA/TransformerEngine/pull/3281)). they came out of weeks of kernel work to train my own architecture in nvfp4 on a dgx spark. the training recipe isn't finished, so it isn't released.
- [easywheels](https://github.com/davidkny22/easywheels-cli). prebuilt cuda wheels, no 30 to 120 minute source builds. retired when uv's team started building the same thing.

## agents

- tasteful-design. my 37-skill coding-agent scaffold. it guides agents through research, design, adversarial review and autonomous builds/write-ups. one skill is a 51-rule writing law naming what makes text read as ai slop. private for now.
- [halt](https://github.com/davidkny22/halt). a plugin that checked each tool call an agent made against the user's rules. released, then shut down.

## thinking

- kantianism: an almost sound moral theory. a philosophy paper (link on request).
- workers need more. a paper that designs a way to govern corporations (link on request).
- [navier-stokes](https://github.com/davidkny22/navier-stokes-conditional). an enstrophy-weighted directional fisher information regularity criterion. conditional, not a proof of global regularity. many rounds of ai red teaming, no human expert has checked it.
- [entropy-attention](https://github.com/davidkny22/entropy-attention) and [r-attention](https://github.com/davidkny22/r-attention). two attention mechanisms i designed and tested. neither beat standard attention across an 8-task battery. published anyway.

brooklyn, new york
