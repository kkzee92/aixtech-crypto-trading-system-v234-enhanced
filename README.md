# AIxTech Crypto Trading System v234-Enhanced

> Enhanced paper-only automated cryptocurrency trading information system with advanced multi-factor adaptive strategies per asset class, refined indicators (Money Flow Index (MFI) proxy for volume-weighted momentum, Rate of Change (ROC) proxy for momentum acceleration, Chande Momentum Oscillator (CMO) proxy for pure momentum, enhanced Keltner/Williams/CCI/OBV/Aroon/Vortex, multi-horizon 5/10/20/50/100/200 with EMA/SMA adaptive regime weighting and volume-price confluence), improved regime detection via multi-indicator clustering, advanced anomaly detection, and strengthened zero-trust cyber/data security architecture. Research and educational purposes only. Builds on v233 and modular patterns from zeekiankok92.

**Disclaimer:** No live order execution, no withdrawal permissions, no financial advice. Cryptocurrency trading involves substantial risk of loss. This is a paper-only information and signal system.

## Overview
Further enhancements over prior versions:

- Added MFI proxy for volume-weighted RSI-like momentum signals
- Added ROC proxy for pure price momentum and acceleration detection
- Added CMO proxy for unsmoothed momentum strength
- Enhanced multi-horizon trend confluence with new momentum and volume weighting
- Improved regime detection combining all proxies, volatility clustering, volume, and momentum extremes
- Improved anomaly detection incorporating MFI extremes, ROC spikes, CMO divergences, and prior indicators (Keltner, Williams, CCI, OBV, etc.)
- Strengthened zero-trust security: further expanded secret redaction (additional L2s like Blast/Mantle/Mode, more AI-agent/RWA/restaking/modular patterns, newer trading SDKs, wallet variants), tighter volume entropy, continuity, gap, spike, multi-indicator consistency, and sequence checks; improved audit log integrity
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
