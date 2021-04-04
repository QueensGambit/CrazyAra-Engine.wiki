The following models are available for download:

#### Release 0.7.0

For release 0.7.0, a pre-initialized model on human games was updated by applying reinforcement learning.

The 45th model update was obtained after generating ~ 1.05 million self-play games. It was also used for the [100 evaluation games](https://github.com/QueensGambit/CrazyAra/wiki/v0.7.0) with _Multi-Variant-Stockfish_:
*   [model-os-45-risev2.zip](https://github.com/QueensGambit/CrazyAra/releases/download/0.7.0/model-os-45-risev2.zip)

The reinforcement learning loop was then continued until a total of ~ 2.37 million self-play games, resulting in the 96th model update:
*   [model-os-96-risev2.zip](https://github.com/QueensGambit/CrazyAra/releases/download/0.7.0/model-os-96-risev2.zip)

#### Release 0.6.0

For release 0.6.0 and all previous releases, models were solely based on supervised learning on the lichess.org data set as described in our [paper](https://arxiv.org/abs/1908.06660).

*   [4-value-8-policy](https://github.com/QueensGambit/CrazyAra/releases/download/0.6.0/4-value-8-policy.zip)
*   [8-value-16-policy](https://github.com/QueensGambit/CrazyAra/releases/download/0.6.0/8-value-16-policy.zip)
*   [8-value-policy-map](https://github.com/QueensGambit/CrazyAra/releases/download/0.6.0/4-value-8-policy.zip)
*   [8-value-policy-map-mobile / RISEv2-mobile](https://github.com/QueensGambit/CrazyAra/releases/download/0.6.0/RISEv2-mobile.zip)
*   [8-value-policy-map-preAct-relu+bn](https://github.com/QueensGambit/CrazyAra/releases/download/0.6.0/RISEv2-mobile.zip)
*   [RISEv1 (CrazyAraFish weights)](https://github.com/QueensGambit/CrazyAra/releases/download/0.6.0/CrazyAraFish_RISEv1.zip)


The following table summarizes the metric evaluation for different model architectures: 

Model | Policy Loss | Value Loss | Policy Accuracy | Trained on data set | Best suited for
---   | ---         | ---        | ---             | ---        | ---
**4-value-8-policy**                  | 1.2184 | 0.7596 | 0.5986 | [lichess.org](https://github.com/QueensGambit/CrazyAra/wiki/Supervised-training) | GPU
**8-value-16-policy**                 | 1.2212 | 0.7601 | 0.5965 | [lichess.org](https://github.com/QueensGambit/CrazyAra/wiki/Supervised-training) | GPU
**8-value-policy-map**                | 1.2008 | **0.7577** | 0.6023 | [lichess.org](https://github.com/QueensGambit/CrazyAra/wiki/Supervised-training) | GPU 
**8-value-policy-map-mobile / RISEv2**         | 1.1968 | 0.7619 | 0.6032 | [lichess.org](https://github.com/QueensGambit/CrazyAra/wiki/Supervised-training) | CPU & GPU (fastest)
**8-value-policy-map-preAct-relu+bn** | **1.1938** | 0.7663 | **0.6042** | [lichess.org](https://github.com/QueensGambit/CrazyAra/wiki/Supervised-training) | GPU 
**RISEv1, [Info](https://github.com/QueensGambit/CrazyAra/wiki/Model-architecture)** | 1.3358 | 0.4407 | 0.5658 | [lichess.org](https://github.com/QueensGambit/CrazyAra/wiki/Supervised-training), [Stockfish](https://github.com/QueensGambit/CrazyAra/wiki/Stockfish-10:-Crazyhouse-Self-Play) | GPU (strongest)