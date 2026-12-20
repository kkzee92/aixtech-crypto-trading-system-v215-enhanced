# Trading Strategies - v215 Enhanced

## Overview
Multi-factor adaptive strategies tailored per asset class. Combines trend, momentum, volatility, volume, and regime information into a scored signal (buy/sell/hold).

## Key Indicators (implemented)
- RSI, MACD histogram, Bollinger %B, Stochastic, ATR, ADX
- TRIX proxy, PVT proxy
- Schaff Trend Cycle (STC) proxy, Klinger Volume Oscillator (KVO) proxy
- Percentage Price Oscillator (PPO) proxy, Volume Oscillator proxy (from v214)
- **New in v215:** Money Flow Index (MFI) proxy, Rate of Change (ROC) proxy
- Multi-horizon trend (5/10/20/50/100/200) with SMA/EMA + adaptive weighting per regime/asset class + volume influence + price-volume confluence
- Regime classification (trending / high_vol / ranging)
- Anomaly detection with extremes across indicators including new ones

## Asset-Class Specific Weighting
Refined weights emphasizing:
- Higher trend + multi-horizon/STC/TRIX/PPO/MFI/ROC for major/perp/layer
- Higher momentum + volume/KVO/Volume Osc/MFI for high_vol/meme/ai
- Higher mean-reversion + volume for stable
- Elevated volume and new factors for defi/rwa/modular

## Scoring & Signals
Composite tanh-normalized score with adaptive thresholds and anomaly dampening (now including MFI/ROC extremes).

All signals informational only. Paper-trading focused. No execution.
