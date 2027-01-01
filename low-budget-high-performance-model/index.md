# Low-Budget High-Performance GPU Recipes

> GCP GPU Pareto frontier and verified serving recipes across LLM, Image, Video, Audio, and Jina AI.

215 verified serving recipes (125 LLM, 25 Image, 10 Video, 23 Audio, 32 Jina AI) across 8 GCP GPU tiers in us-central1. Lowest rates use Spot where available, Flex-Start or on-demand otherwise, and the Cloud Run active rate for serverless. Measurements: 2026-12-01, 2026-12-02, 2026-12-05, 2026-12-09, 2026-12-18, 2026-12-27, 2026-12-29, 2027-01-01.

Interactive explorer: https://hanxiao.io/low-budget-high-performance-model/. Agent index: https://hanxiao.io/low-budget-high-performance-model/llms.txt. Agent skill: https://hanxiao.io/low-budget-high-performance-model/SKILL.md. Catalog: https://hanxiao.io/low-budget-high-performance-model/catalog.json. MCP server card: https://mcp.hanxiao.io/low-budget/server-card. Source: https://github.com/hanxiao/low-budget-high-performance.

## Hardware tiers

| GPU | GCP SKU | VRAM | RAM | Lowest $/h | Peak AA v5 | Strongest LLM | Peak tok/s | Lowest $/M |
| --- | --- | ---: | ---: | ---: | ---: | --- | ---: | ---: |
| T4 | GCE n1-standard-4 | 16 GB | 15 GB | $0.32 (spot) | 25.0 | Qwen4-35B-A3B | 83.8 | $1.05 |
| L4 | GCE g2-standard-8 | 24 GB | 32 GB | $0.51 (spot) | 34.0 | Muse-Glimmer-1.5-30B | 158.6 | $0.89 |
| RTX PRO 6000 ×¼ | GCE g4-standard-12 | 24 GB | 45 GB | $0.53 (spot) | 34.0 | Muse-Glimmer-1.5-30B | 203.6 | $0.73 |
| RTX PRO 6000 ×½ | GCE g4-standard-24 | 48 GB | 90 GB | $1.06 (spot) | 34.0 | Muse-Glimmer-1.5-30B | 333.0 | $0.89 |
| RTX PRO 6000 ×½ | Cloud Run 0.5 GPU | 48 GB | 40 GB | $1.59 (serverless) | 25.0 | Qwen4-35B-A3B | 300.5 | $1.47 |
| RTX PRO 6000 ×1 | GCE g4-standard-48 | 96 GB | 180 GB | $1.85 (spot) | 41.0 | Ling-3.3-flash | 497.8 | $1.03 |
| RTX PRO 6000 ×1 | Cloud Run 1 GPU | 96 GB | 80 GB | $3.19 (serverless) | 28.0 | Qwen3.8-Flash-Next | 257.1 | $3.44 |
| A100 | GCE a2-highgpu-1g | 40 GB | 85 GB | $2.20 (spot) | 34.0 | Muse-Glimmer-1.5-30B | 162.8 | $3.76 |

## LLM Pareto frontier

| Model | GPU | AA v5 | $/M output | Decode tok/s | Recipe |
| --- | --- | ---: | ---: | ---: | --- |
| Nanbeige4.3-3B | RTX PRO 6000 ×¼ (g4-quarter) | 15.0 | $0.74 | 199.5 | `g4-quarter-nanbeige43-3b-q4km-dflash2` |
| Qwen4-35B-A3B | RTX PRO 6000 ×¼ (g4-quarter) | 25.0 | $1.16 | 127.8 | `g4-quarter-qwen4-35b-a3b-iq4xs` |
| Qwen3.8-Flash-Next | RTX PRO 6000 ×½ (g4-half) | 28.0 | $1.74 | 170.1 | `g4-half-flashnext-iq1s` |
| Muse-Glimmer-1.5-30B | RTX PRO 6000 ×¼ (g4-quarter) | 34.0 | $1.91 | 77.2 | `g4-quarter-muse15-q4kxl-dflash2-fp16kv` |
| DeepSeek-V4.1-Flash-1214 | RTX PRO 6000 ×1 (g4-full) | 38.0 | $6.25 | 82.2 | `g4-full-ds41-1214` |
| Ling-3.3-flash | RTX PRO 6000 ×1 (g4-full) | 41.0 | $9.25 | 55.5 | `g4-full-ling33-flash-iq1m` |

## LLM recipes by GPU tier

### T4 16 GB (GCE n1-standard-4, $0.32/h spot)

| Model | AA v5 | Quant | Speculation | Context | Decode on / off | $/M best | Recipe |
| --- | ---: | --- | --- | ---: | --- | ---: | --- |
| Qwen4-35B-A3B | 25.0 | UD-IQ2_XXS (12.4 GB + 11.5 GB Engram CPU) | draft-mtp n=2 | 206,592 | 63.0 / 62.8 | $1.40 | `t4-qwen4-35b-a3b-iq2xxs` |
| Inkling-2-Mini | 20.1 | UD-Q2_K_XL (9.1 GB) | draft-dspark n=3 | 450,560 | 31.5 / 31.5 | $2.79 | `t4-inkling-q2` |
| Inkling-2-Mini | 20.1 | UD-IQ3_XXS (11.7 GB) | draft-dspark n=3 | 264,192 | 29.5 / 29.3 | $2.98 | `t4-inkling-iq3` |
| Qwen3.8-27B | 20.1 | UD-Q2_K_XL (10.0 GB) | draft-mtp n=4 | 196,864 | 14.2 / 17.0 | $5.18 | `t4-qwen38-27b-q2` |
| Qwen3.6-35B-A3B | 19.0 | UD-Q2_K_XL (12.3 GB) | none | 32,768 | 62.9 / 63.4 | $1.39 | `t4-qwen36-35b-a3b-q2kxl` |

### L4 24 GB (GCE g2-standard-8, $0.51/h spot)

| Model | AA v5 | Quant | Speculation | Context | Decode on / off | $/M best | Recipe |
| --- | ---: | --- | --- | ---: | --- | ---: | --- |
| Muse-Glimmer-1.5-30B | 34.0 | UD-Q4_K_XL (15.7 GB) | draft-dflash2 n=15 | 470,528 | 57.1 / 57.3 | $2.48 | `l4-muse15-q4kxl-dflash2-fp16kv` |
| Muse-Glimmer-1.5-30B | 34.0 | UD-Q4_K_XL (15.7 GB) | draft-dflash2 n=15 | 1,048,576 | 49.3 / 49.6 | $2.86 | `l4-muse15-q4kxl-dflash2-kvq4` |
| Qwen4-35B-A3B | 25.0 | UD-IQ4_XS (20.5 GB + 11.5 GB Engram CPU) | draft-mtp n=2 | 184,576 | 90.5 / 93.4 | $1.52 | `l4-qwen4-35b-a3b-iq4xs` |
| Inkling-2-Mini | 20.1 | UD-Q4_K_XL (16.4 GB) | draft-dspark n=3 | 399,360 | 58.8 / 58.7 | $2.41 | `l4-inkling-q4` |
| Qwen3.8-27B | 20.1 | UD-Q4_K_XL (16.4 GB) | draft-dflash2 n=7 | 218,112 | 46.9 / 50.6 | $2.81 | `l4-qwen38-27b-dflash2` |

### RTX PRO 6000 ×¼ 24 GB (GCE g4-standard-12, $0.53/h spot)

| Model | AA v5 | Quant | Speculation | Context | Decode on / off | $/M best | Recipe |
| --- | ---: | --- | --- | ---: | --- | ---: | --- |
| Muse-Glimmer-1.5-30B | 34.0 | UD-Q4_K_XL (15.7 GB) | draft-dflash2 n=15 | 401,664 | 77.2 / 77.2 | $1.91 | `g4-quarter-muse15-q4kxl-dflash2-fp16kv` |
| Muse-Glimmer-1.5-30B | 34.0 | UD-Q4_K_XL (15.7 GB) | draft-dflash2 n=15 | 1,022,976 | 69.4 / 69.4 | $2.13 | `g4-quarter-muse15-q4kxl-dflash2-kvq4` |
| Qwen4-35B-A3B | 25.0 | UD-IQ4_XS (20.5 GB + 11.5 GB Engram CPU) | draft-mtp n=2 | 121,344 | 122.8 / 127.8 | $1.16 | `g4-quarter-qwen4-35b-a3b-iq4xs` |
| Qwen3.8-27B | 20.1 | UD-Q4_K_XL (16.4 GB) | draft-dflash2 n=7 | 175,360 | 84.7 / 88.3 | $1.67 | `g4-quarter-qwen38-27b-dflash2` |
| Inkling-2-Mini | 20.1 | UD-Q4_K_XL (16.4 GB) | draft-dspark n=3 | 326,144 | 75.5 / 75.5 | $1.96 | `g4-quarter-inkling-q4` |

### RTX PRO 6000 ×½ 48 GB (GCE g4-standard-24, $1.06/h spot)

| Model | AA v5 | Quant | Speculation | Context | Decode on / off | $/M best | Recipe |
| --- | ---: | --- | --- | ---: | --- | ---: | --- |
| Muse-Glimmer-1.5-30B | 34.0 | UD-Q4_K_XL (15.7 GB) | draft-dflash2 n=15 | 1,048,576 | 139.5 / 139.9 | $2.11 | `g4-half-muse15-q4kxl-dflash2` |
| Muse-Glimmer-1.5-30B | 34.0 | Q8_0 (29.6 GB) | draft-dflash2 n=15 | 1,048,576 | 89.8 / 89.8 | $3.29 | `g4-half-muse15-q8-dflash2` |
| Qwen3.8-Flash-Next | 28.0 | UD-IQ1_S (66.4 GB) | draft-mtp n=5 | 262,144 | 140.1 / 170.1 | $1.74 | `g4-half-flashnext-iq1s` |
| Qwen4-35B-A3B | 25.0 | UD-Q4_K_XL (24.7 GB + 11.5 GB Engram CPU) | draft-mtp n=2 | 1,011,968 | 175.5 / 182.6 | $1.62 | `g4-half-qwen4-35b-a3b-q4kxl` |
| Qwen4-35B-A3B | 25.0 | UD-Q8_K_XL (40.5 GB + 21.8 GB Engram CPU) | draft-mtp n=2 | 429,824 | 138.0 / 146.2 | $2.02 | `g4-half-qwen4-35b-a3b-q8kxl` |

### RTX PRO 6000 ×½ 48 GB (Cloud Run 0.5 GPU, $1.59/h serverless)

| Model | AA v5 | Quant | Speculation | Context | Decode on / off | $/M best | Recipe |
| --- | ---: | --- | --- | ---: | --- | ---: | --- |
| Qwen4-35B-A3B | 25.0 | UD-Q4_K_XL (24.7 GB + 11.5 GB Engram RAM) | draft-mtp n=2 | 1,000,192 | 182.4 / 189.3 | $2.34 | `cr-half-qwen4-35b-a3b-q4kxl` |
| Qwen3.8-27B | 20.1 | UD-Q4_K_XL (16.4 GB) | draft-dflash2 n=7 | 262,144 | 141.3 / 161.2 | $2.75 | `cr-half-qwen38-27b-dflash2` |
| Inkling-2-Mini | 20.1 | UD-Q4_K_XL (16.4 GB) | draft-dspark n=3 | 1,048,576 | 135.1 / 135.0 | $3.28 | `cr-half-inkling-q4` |
| Inkling-2-Mini | 20.1 | UD-Q8_K_XL (21.3 GB, lossless) | draft-dspark n=3 | 1,048,576 | 124.5 / 124.4 | $3.55 | `cr-half-inkling-q8` |
| Qwen3.8-27B | 20.1 | UD-Q8_K_XL (29.3 GB) | draft-mtp n=4 | 262,144 | 70.7 / 75.2 | $5.88 | `cr-half-qwen38-27b-q8` |

### RTX PRO 6000 ×1 96 GB (GCE g4-standard-48, $1.85/h spot)

| Model | AA v5 | Quant | Speculation | Context | Decode on / off | $/M best | Recipe |
| --- | ---: | --- | --- | ---: | --- | ---: | --- |
| Ling-3.3-flash | 41.0 | IQ1_M (139.1 GB) | draft-dspark n=5 (Q4_K_M) | 131,072 | 38.6 / 55.5 | $9.25 | `g4-full-ling33-flash-iq1m` |
| Ling-3.3-flash | 41.0 | IQ2_S (171.0 GB) | draft-dspark n=5 (Q4_K_M) | 131,072 | 35.9 / 41.4 | $12.40 | `g4-full-ling33-flash-iq2s` |
| DeepSeek-V4.1-Flash-1214 | 38.0 | UD-IQ1_S (233 GB, 122 GB active + NVMe Engram) | draft-dspark n=2 (Q8_0) | 131,072 | 73.4 / 82.2 | $6.25 | `g4-full-ds41-1214` |
| Muse-Glimmer-1.5-30B | 34.0 | UD-Q4_K_XL (15.7 GB) | draft-dflash2 n=15 | 1,048,576 | 248.2 / 248.7 | $2.06 | `g4-full-muse15-q4kxl-dflash2` |
| Muse-Glimmer-1.5-30B | 34.0 | Q8_0 (29.6 GB) | draft-dflash2 n=15 | 1,048,576 | 163.9 / 164.1 | $3.13 | `g4-full-muse15-q8-dflash2` |

### RTX PRO 6000 ×1 96 GB (Cloud Run 1 GPU, $3.19/h serverless)

| Model | AA v5 | Quant | Speculation | Context | Decode on / off | $/M best | Recipe |
| --- | ---: | --- | --- | ---: | --- | ---: | --- |
| Qwen3.8-Flash-Next | 28.0 | UD-IQ1_S (66.4 GB) | draft-mtp n=5 | 65,536 | 193.1 / 12.3 | $4.58 | `cr-full-flashnext-iq1s` |
| Qwen4-35B-A3B | 25.0 | UD-Q4_K_XL (24.7 GB + 11.5 GB Engram RAM) | draft-mtp n=2 | 1,048,576 | 236.2 / 257.1 | $3.44 | `cr-full-qwen4-35b-a3b-q4kxl` |
| Qwen3.8-27B | 20.1 | NVFP4/FP8 (20.2 GB, ModelOpt) | DFlash2 n=8 (FP8) | 262,144 | 220.0 / 235.4 | $3.76 | `cr-full-qwen38-27b-sglang-nvfp4` |
| Qwen3.8-27B | 20.1 | UD-Q4_K_XL (16.4 GB) | draft-mtp n=4 | 262,144 | 172.2 / 180.9 | $4.89 | `cr-full-qwen38-27b-q4` |
| Inkling-2-Mini | 20.1 | UD-Q8_K_XL (21.3 GB, lossless) | draft-dspark n=3 | 1,048,576 | 165.1 / 165.5 | $5.35 | `cr-full-inkling-q8` |

### A100 40 GB (GCE a2-highgpu-1g, $2.20/h spot)

| Model | AA v5 | Quant | Speculation | Context | Decode on / off | $/M best | Recipe |
| --- | ---: | --- | --- | ---: | --- | ---: | --- |
| Muse-Glimmer-1.5-30B | 34.0 | UD-Q4_K_XL (15.7 GB) | draft-dflash2 n=15 | 1,048,576 | 162.4 / 162.8 | $3.76 | `a100-muse15-q4kxl-dflash2` |
| Qwen4-35B-A3B | 25.0 | UD-Q4_K_XL (24.7 GB + 11.5 GB Engram CPU) | draft-mtp n=2 | 705,280 | 134.6 / 141.1 | $4.34 | `a100-qwen4-35b-a3b-q4kxl` |
| Qwen3.8-27B | 20.1 | UD-Q4_K_XL (16.4 GB) | draft-mtp n=4 | 262,144 | 106.8 / 118.8 | $5.15 | `a100-qwen38-27b-q4` |
| Inkling-2-Mini | 20.1 | UD-Q8_K_XL (21.3 GB, lossless) | draft-dspark n=3 | 1,048,576 | 89.6 / 89.6 | $6.83 | `a100-inkling-q8` |

## Image highlights

| Model | GPU | AA Elo | $/1k images | Images/hr | Edit | Recipe |
| --- | --- | ---: | ---: | ---: | :---: | --- |
| FLUX.2-klein-4B | RTX PRO 6000 ×1 (g4-full) | 931 | $0.34 | 5422 | yes | `g4-full-img-flux2-klein-4b` |
| FLUX.3 Image Klein | RTX PRO 6000 ×1 (g4-full) | 1039 | $0.53 | 3462 | yes | `g4-full-img-flux3-klein-q4km-sdcpp` |
| Qwen-Image-2.1-Turbo | RTX PRO 6000 ×1 (g4-full) | 1064 | $1.04 | 1771 | yes | `g4-full-img-qwen-image-2.1-turbo` |
| MiniMax-H3-Image (Q4) | RTX PRO 6000 ×½ (g4-half) | 1065 | $1.57 | 678 | yes | `g4-half-img-minimax-h3-image-q4kxl-sdcpp` |

## Video highlights

| Model | GPU | Quality tier | $/min video | Clips/hr | I2V | Recipe |
| --- | --- | :---: | ---: | ---: | :---: | --- |
| Wan 2.1 1.3B CausVid (4-step) | RTX PRO 6000 ×½ (g4-half) | 1.3B 4-step · 480p | $0.062 | 204 | no | `g4-half-vid-wan21-1.3b-causvid-4step` |
| Wan 2.2 A14B LightX2V (480p) | RTX PRO 6000 ×1 (g4-full) | 14B MoE 4-step · 480p | $0.167 | 131 | no | `g4-full-vid-wan22-a14b-lightx2v-4step-480p` |

## Audio highlights

| Model | Type | GPU | Speech Elo | RTF | $/hr audio | $/1M chars | Clone | Recipe |
| --- | --- | --- | ---: | ---: | ---: | ---: | :---: | --- |
| Kokoro 82M | tts | RTX PRO 6000 ×¼ (g4-quarter) | 1060 | 112.60 | $0.0047 | $0.09 | no | `g4-quarter-tts-kokoro-82m` |
| Phonon 31M | tts | RTX PRO 6000 ×½ (g4-half) | 1108 | 15.38 | $0.0691 | $1.05 | no | `g4-half-tts-phonon-31m` |

## Jina AI highlights

### Embeddings

| Model | GPU | 5-Bench | MTEB | tok/s | Peak VRAM | $/1M tok | Recipe |
| --- | --- | ---: | ---: | ---: | ---: | ---: | --- |
| jina-embeddings-v5.1-omni-nano | RTX PRO 6000 ×¼ (g4-quarter) | 53.3 | 65.5 | 92,440.7 | 7.80 GB | $0.0016 | `g4-quarter-jina-embed-v51-nano-merged` |
| jina-embeddings-v5.1-omni-nano | RTX PRO 6000 ×½ (g4-half) | 53.3 | 65.5 | 135,810.6 | 0.97 GB | $0.0022 | `g4-half-jina-embed-v51-nano-gguf-q8-0` |
| jina-embeddings-v5.1-omni-nano | L4 (l4) | 53.3 | 65.5 | 63,742.5 | 0.85 GB | $0.0022 | `l4-jina-embed-v51-nano-gguf-q8-0` |
| jina-embeddings-v5.1-omni-small | RTX PRO 6000 ×¼ (g4-quarter) | 56.2 | 67.1 | 21,727.6 | 15.27 GB | $0.0068 | `g4-quarter-jina-embed-v51-small-merged` |
| jina-embeddings-v5.1-omni-small | RTX PRO 6000 ×½ (g4-half) | 56.2 | 67.1 | 22,614.7 | 17.96 GB | $0.0131 | `g4-half-jina-embed-v51-small` |

### Reranker

| Model | GPU | BEIR | MIRACL | pairs/s | Peak VRAM | $/1M pairs | Recipe |
| --- | --- | ---: | ---: | ---: | ---: | ---: | --- |
| jina-reranker-v3.5 | RTX PRO 6000 ×¼ (g4-quarter) | 63.2 | 74.1 | 298.86 | 9.83 GB | $0.4939 | `g4-quarter-jina-reranker-v35` |
| jina-reranker-v3.5 | RTX PRO 6000 ×½ (g4-half) | 63.2 | 74.1 | 556.16 | 9.99 GB | $0.5308 | `g4-half-jina-reranker-v35` |
| jina-reranker-v3.5 | T4 (t4) | 63.2 | 74.1 | 87.74 | 7.10 GB | $1.0033 | `t4-jina-reranker-v35-gguf-q8-0` |

### OCR

| Model | GPU | olmOCR | OmniDoc | pages/s | Peak VRAM | $/1k pages | Recipe |
| --- | --- | ---: | ---: | ---: | ---: | ---: | --- |
| jina-ocr-v1 | RTX PRO 6000 ×1 (g4-full) | 83.4 | 91.1 | 4.619 | 85.93 GB | $0.1111 | `g4-full-jina-ocr-v1-fastmtp` |

### Decision

| Model | GPU | Decision Idx | Sec Idx | q/s | Peak VRAM | $/1M q | Recipe |
| --- | --- | ---: | ---: | ---: | ---: | ---: | --- |
| jina-decision-v1 | RTX PRO 6000 ×¼ (g4-quarter) | 69.6 | 82.2 | 110.61 | 22.13 GB | $1.3345 | `g4-quarter-jina-decision-v1-nvfp4` |
| jina-decision-v1 | RTX PRO 6000 ×½ (g4-half) | 69.6 | 82.2 | 216.67 | 45.46 GB | $1.3625 | `g4-half-jina-decision-v1-nvfp4` |
| jina-decision-v1 | RTX PRO 6000 ×1 (g4-full) | 69.6 | 82.2 | 303.29 | 90.33 GB | $1.6926 | `g4-full-jina-decision-v1-nvfp4` |
| jina-decision-v1 | RTX PRO 6000 ×1 (g4-full) | 69.8 | 82.3 | 220.44 | 89.48 GB | $2.3288 | `g4-full-jina-decision-v1-bf16` |

## Cloud Run GPU vs GCE G4

Cloud Run GPU and GCE G4 attach the same NVIDIA RTX PRO 6000 silicon, but differ in host memory, local storage, ECC, and billing. Half-card: $1.59/h on Cloud Run (40 GB RAM) vs $1.06/h on GCE g4-standard-24 spot (90 GB RAM), +50%; Full-card: $3.19/h on Cloud Run (80 GB RAM) vs $1.85/h on GCE g4-standard-48 spot (180 GB RAM), +72%. Cloud Run scales to $0/h when idle behind managed HTTPS and fits bursty or low-duty-cycle services up to the largest model its RAM holds. GCE G4 has more host RAM and local NVMe, and is cheaper per active GPU-hour for sustained sweeps and large MoE recipes.

## MCP

Remote Streamable HTTP MCP endpoint: `https://mcp.hanxiao.io/low-budget`

Claude Code:

```bash
claude mcp add --transport http low-budget https://mcp.hanxiao.io/low-budget
```

Codex:

```bash
codex mcp add low-budget --url https://mcp.hanxiao.io/low-budget
```

MCP JSON:

```json
{
  "mcpServers": {
    "low-budget": {
      "type": "http",
      "url": "https://mcp.hanxiao.io/low-budget"
    }
  }
}
```

curl JSON-RPC:

```bash
curl -s https://mcp.hanxiao.io/low-budget \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json, text/event-stream' \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/list","params":{}}'
```

| Tool | Purpose |
| --- | --- |
| `list_gpus` | Survey all 8 GCP GPU tiers with NVIDIA GPU, GCP SKU, VRAM, RAM, OD/Flex/Spot $/h, and per-modality capability ceilings |
| `recommend_model` | Solve min_cost(max_perf(model)) for a modality including Jina AI embeddings, reranker, OCR, and decision, GPU, budget, VRAM, task, vision/edit/I2V/clone, or context constraint |
| `get_recipe` | Return self-contained gcloud, serving, and teardown commands or Cloud Run YAML using `$ENV_VAR` placeholders and a `required_env_vars` checklist |

Resources:

- `lbhp://catalog`: full sanitized catalog with machines, recipes, media, and Jina AI tables
- `lbhp://frontier/llm`: compact AA v5 vs $/M output token frontier
- `lbhp://frontier/jina`: compact per-task Jina AI frontier for embeddings, reranker, OCR, and decision

## Teardown

Delete every GCE VM and Cloud Run service as soon as the probe or task ends. Do not leave idle GPU instances or services running.

```bash
gcloud compute instances delete "$VM_NAME" --zone="$GCP_ZONE" --quiet
gcloud run services delete "$SERVICE_NAME" --region="$GCP_REGION" --quiet
gcloud compute instances list --filter='name~^lbhp-' --format='value(name,zone,status)'
```

Every `get_recipe` response uses explicit `$ENV_VAR` placeholders with a `required_env_vars` checklist and embeds no credentials.
