# Supplementary Audio Samples

Supplementary materials for anonymous Interspeech 2026 submission:  
**"Remember to Forget: Toward Continual Speaker Identity Unlearning in Zero-Shot Text-to-Speech"**

## Overview

We provide audio samples to complement the automatic evaluation (SIM, WER) presented in the paper. Samples demonstrate the effect of **continual speaker identity unlearning** across three sequential forget requests ($f_1 \rightarrow f_2 \rightarrow f_3$) using two methods:

**TGU** and **CAFish** (Ours)

## Structure
Each method directory contains `request_{1,2,3}/` subdirectories, each with `remain/` and `forget/` splits.

```
supplementary/
├── source/                        # Source Audio used as input to generate following audios
│   ├── remain/
│   └── forget/
├── TGU/
│   ├── request_1/                   # After unlearning f1
│   ├── request_2/                   # After unlearning f1 → f2
│   └── request_3/                   # After unlearning f1 → f2 → f3
│       ├── remain/
│       └── forget/
├── CAFish/                          # (same structure as TGU)
│   ├── request_1/
│   ├── request_2/
│   └── request_3/
└── README.md
```

## What to Listen For

- **Forget speakers (SIM-F ↓):** After unlearning, generated speech for forget speakers should sound **dissimilar** to the original speaker identity. Lower speaker similarity indicates more effective unlearning.
- **Remain speakers (SIM-R ↑):** Speech quality and speaker similarity for retain speakers should be **preserved** across all requests.
- **TGU vs. CAFish:** In TGU, listen for previously forgotten speakers being **"revived"** after subsequent requests (e.g., $f_1$'s identity re-emerges after unlearning $f_2$). CAFish prevents this catastrophic re-learning.

## Key Observation

TGU successfully forgets the current target speaker but **revives** previously unlearned speakers — the "forgetting to forget" problem. CAFish maintains unlearning persistence across all steps by protecting parameters modified during prior unlearning operations.