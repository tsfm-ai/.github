<div align="center">

# TSFM.ai

**Time-series foundation models as a service**

One API. 49+ pretrained forecasters. No fine-tuning required.

[![Website](https://img.shields.io/badge/Website-tsfm.ai-blue?style=flat-square)](https://tsfm.ai)
[![Docs](https://img.shields.io/badge/Docs-tsfm.ai%2Fdocs-green?style=flat-square)](https://tsfm.ai/docs)
[![API Reference](https://img.shields.io/badge/API-Reference-orange?style=flat-square)](https://tsfm.ai/docs/api)
[![Pricing](https://img.shields.io/badge/Pricing-View%20Plans-purple?style=flat-square)](https://tsfm.ai/pricing)
[![HuggingFace](https://img.shields.io/badge/🤗-Hugging%20Face-yellow?style=flat-square)](https://huggingface.co/TSFM-ai)

</div>

---

TSFM.ai hosts every major open-weights time-series foundation model behind one consistent inference API — so you can benchmark, compare, and ship forecasts without managing GPU infrastructure or model weights.

## Quick Start

```bash
curl -X POST https://api.tsfm.ai/v1/forecast \
  -H "Authorization: Bearer $TSFM_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "amazon/chronos-2",
    "inputs": [{"target": [10, 12, 11, 13, 14, 15, 14, 16, 18, 17]}],
    "parameters": {"prediction_length": 24, "quantiles": [0.1, 0.5, 0.9]}
  }'
```

```python
from tsfm import Tsfm

client = Tsfm()
forecast = client.forecast(
    model="amazon/chronos-2",
    inputs=[{"target": [10, 12, 11, 13, 14, 15, 14, 16, 18, 17]}],
    parameters={"prediction_length": 24, "quantiles": [0.1, 0.5, 0.9]},
)
print(forecast.predictions[0].mean)
```

## Hosted Models

49+ pretrained models from leading research labs, including:

| Family | Models |
|--------|--------|
| **Chronos** | Chronos, Chronos-Bolt, Chronos-2 |
| **TimesFM** | TimesFM 2.0, 2.5 |
| **Moirai** | Moirai 1.x, 2.0, MoE |
| **Granite** | Granite TTM |
| **Others** | TiRex, Toto, TimeMoE, MOMENT, Sundial, Timer, Lag-Llama, TEMPO, Kairos, YingLong, Kronos, TSPulse, PatchTST, FlowState, and more |

→ Full model list on [Hugging Face](https://huggingface.co/collections/TSFM-ai/time-series-foundation-models-served-by-tsfmai-69e2baca51579e4b126dbf20)

## Benchmarks

- [GIFT-Eval](https://tsfm.ai/benchmarks/gift-eval) — standardized evaluation across datasets and horizons
- [Impermanent](https://tsfm.ai/benchmarks/impermanent) — live leaderboard tracking model performance over time

## Links

- 🌐 [Website](https://tsfm.ai)
- 📖 [Documentation](https://tsfm.ai/docs)
- 📊 [Blog](https://tsfm.ai/blog)
- 🤗 [Hugging Face](https://huggingface.co/TSFM-ai)
- 💬 General: hello@tsfm.ai
- 🏢 Enterprise: sales@tsfm.ai
