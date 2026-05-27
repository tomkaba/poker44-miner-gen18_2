# Poker44-gen18_2

Minimal release repository for Poker44 miner runtime scoring.

This repository is a standalone miner variant prepared for production rollout with the gen18_tens2_0.988104 TorchScript scorer and a 0.988104 decision threshold.

## Quick start

```bash
git clone https://github.com/tomkaba/poker44-miner-gen18_2.git
cd poker44-miner-gen18_2
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
pip install -e .
```

## Run Miner

```bash
python neurons/miner.py
```

or legacy wrapper:

```bash
./start_miner.sh HOTKEY_ID[,HOTKEY_ID2,...]
```

## Implementation

- Launcher: start_miner.sh
- Scorer entrypoint: poker44/miner_heuristics.py
- Entry point: neurons/miner.py
- Runtime model: weights/gen18_tens2_0.988104.ts

Base release lineage: gen13tens34 with TorchScript artifact replaced by gen18_tens2_0.988104 and decision threshold set to 0.988104.

Manifest implementation SHA256 is computed from:

- start_miner.sh
- weights/gen18_tens2_0.988104.ts
- neurons/miner.py
- poker44/__init__.py
- poker44/base/miner.py
- poker44/base/neuron.py
- poker44/miner_heuristics.py
- poker44/utils/config.py
- poker44/utils/misc.py
- poker44/utils/model_manifest.py
- poker44/validator/synapse.py
