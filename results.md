## Results

| Variant | Runs ok | Correctness (1-5) | Citations (1-5) | Tokens/run | Peak prompt (tokens) | Steps/run | Seconds/run | Est. cost $/run | Tokens vs baseline |
|---|---|---|---|---|---|---|---|---|---|
| baseline | 5/5 | 5.00 | 5.00 | 6,595.20 | 2,336.60 | 7.00 | 12.09 | 0.00 | +0% |
| critic | 5/5 | 5.00 | 5.00 | 40,514.00 | 12,896.20 | 31.20 | 73.27 | 0.01 | +514% |
| compact | 5/5 | 5.00 | 5.00 | 4,557.40 | 949.40 | 7.00 | 13.56 | 0.00 | -31% |

## Behaviour of each component

| Variant | Avg notes | Avg pages read | Critic revised answer (% runs) | Avg text changed by critic (%) | Re-plan changed plan (% runs) | Avg schema retries | Schema fallback (% runs) |
|---|---|---|---|---|---|---|---|
| baseline | 7.60 | 2.00 | - | - | - | - | - |
| critic | 7.80 | 2.00 | 100.00 | 60.06 | - | - | - |
| compact | 8.00 | 2.00 | - | - | - | - | - |

Model: `gemini-flash-lite-latest`. Token cost is estimated from the price constants in config.py.
