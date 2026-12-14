# Hello there! My name is Nirek Jaiswal

3rd-year B.Tech AI & ML student at TCET and ML Intern at Heta Datain — building ML systems from first principles, auditing messy real-world data, and running controlled ablations to see what actually moves the needle.

### What am I spending my time on?

* **Passion project: [`llama-from-scratch`](https://github.com/nireknj/llama-from-scratch)** — a LLaMA-style decoder-only transformer built from raw `nn.Parameter` ops (RMSNorm, RoPE, SwiGLU, GQA, pre-allocated KV cache, and byte-level BPE). Verified with 18 numerical parity tests (`pytest`), cutting KV-cache memory by 50%–75% and speeding up autoregressive decoding by 2.49× with bit-for-bit greedy parity.
* **Passion project: [`sec-10k-hybrid-rag`](https://github.com/nireknj/sec-10k-hybrid-rag)** — an evaluated Hybrid RAG system over SEC EDGAR 10-K filings (NVDA, AAPL, MSFT) built to eliminate financial hallucinations. Combines table-preserving PyMuPDF ingestion, Qdrant + BM25 RRF, a `bge-reranker-v2-m3` abstention gate, and a citation-verified SSE streaming React UI — with every pipeline upgrade proven on a 120-query, 4-stage ablation suite.
* **Passion project: [`fireSight`](https://github.com/nireknj/firesight)** — multi-modal wildfire risk and spread prototype fusing 4.17M+ MODIS FIRMS records with Sentinel-2, Landsat-8/9, SRTM DEM, and weather streams into an 11-channel 100m grid (`XGBoost` + `SHAP`, 0.8533 AUC-ROC / 0.88 recall), paired with a 12-hour Rothermel cellular automata simulator (`3885×2220` grid).
* **Work & Research:** Building causal 96-slot industrial forecasting and real-time Multi-Armed Bandit RL engines at **Heta Datain**, and leading applied AI workshops (*AstroManthan*) as Chairperson of **Astronomy Club TCET**.

---

* [LinkedIn](https://linkedin.com/in/nirekjaiswal1104) · [Email](mailto:nirekjaiswal1104@gmail.com)
