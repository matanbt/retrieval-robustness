# The Shape of Robustness: Understanding and Mitigating Corpus Poisoning Through Embedding Geometry

**Authors:** Matan Ben-Tov\*, Yoray Herzberg\*, and Mahmood Sharif (Tel Aviv University)  
*\*Equal contribution*

> **Code coming soon!**  
> We are currently preparing the public release of our code and artifacts.

## What Will Be Included

This repository will contain the code and data to reproduce the paper's core contributions:

- **`PoisonTEB`** — our scalable corpus-poisoning evaluation suite, including dataset construction, attack implementations (`PERFECT`, accelerated `GASLITE`, adaptive & baseline attacks), embedding-geometry measures (`TwoNN`, `CosAvg`, $k$-skewness), and utility evaluations (`NanoBEIR`, `MTEB`).
- **`HEART`** — our contrastive fine-tuning defense (training scripts, clustered batch sampling, and loss configurations), along with implementations/adaptations of the evaluated defense baselines (`MP`, `LS`, `SNN`, `QBNorm`, `ReliabilityRAG`, `CosReg`, `IsoScore`, `HighTemp`).
