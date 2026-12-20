# AIxTech Crypto Trading System v215-Enhanced

> Enhanced paper-only automated cryptocurrency trading information system with advanced multi-factor adaptive strategies per asset class, refined indicators (Money Flow Index (MFI) proxy, Rate of Change (ROC) proxy, enhanced multi-horizon adaptive weighting with volume-price confluence), advanced anomaly detection, and strengthened zero-trust cyber/data security architecture. Research and educational purposes only. Builds on v214 and prior + modular patterns from zeekiankok92.

**Disclaimer:** No live order execution, no withdrawal permissions, no financial advice. Cryptocurrency trading involves substantial risk of loss. This is a paper-only information and signal system.

## Overview
Further enhancements over v214:

- Added Money Flow Index (MFI) proxy for volume-weighted momentum
- Added Rate of Change (ROC) proxy for momentum acceleration
- Refined multi-horizon trend confluence with further adaptive weighting and volume-price influence
- Improved anomaly detection incorporating new indicators (MFI extremes, ROC extremes)
- Strengthened zero-trust security: expanded secret redaction (more AI-agent, RWA, restaking, modular DA, Story Protocol, Eclipse patterns), tighter volume entropy and continuity checks
- Synthetic data mode by default for CI and safe development
- Modular structure for extensibility, inspired by zeekiankok92 AI harness patterns

## Quick Start
```bash
python3 -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
PYTHONPATH=src python -m crypto_trading demo
PYTHONPATH=src python -m crypto_trading demo --asset-class defi
PYTHONPATH=src python -m crypto_trading demo --asset-class perp
PYTHONPATH=src python -m crypto_trading demo --asset-class layer2
PYTHONPATH=src python -m crypto_trading demo --asset-class meme
PYTHONPATH=src python -m crypto_trading demo --asset-class high_vol
PYTHONPATH=src python -m crypto_trading demo --asset-class ai
```

## Architecture
See [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md).

## Strategies
See [docs/trading-strategies.md](docs/trading-strategies.md).

## Security
See [SECURITY.md](SECURITY.md).

## Licence
MIT
