# DeFi user behavior clustering

> Archived (2025).

Who uses DeFi on Ethereum, and how? Two years of on-chain activity (2023-2024) across 11 protocols, collected into
an open dataset, turned into 62 behavioral features per address, then clustered. A Streamlit app scores any address
against its cluster and generates a written report.

Dataset on [Hugging Face](https://huggingface.co/datasets/mriusero/DeFi-Protocol-Data-on-Ethereum-2023-2024).

## Data

| | |
|---|---|
| Period | 31 Dec 2022 to 30 Dec 2024 |
| Protocols | DEX (Uniswap, Curve, Balancer), lending (Aave, Maker), stablecoins (USDT, USDC, DAI), yield farming (Yearn, Harvest), NFT lending (NFTfi) |
| Transactions | 22,682,739 |
| Addresses | 6,876,845 |
| Market data | 177,955 hours |

Cited in *A Scalable Ensemble ML Framework for Phishing Detection in Ethereum* (Karabük University, IJANSER,
vol. 10, 2026). Also available on Kaggle.

An ETL pipeline pulls contracts, transactions, users and market data into Parquet files, published on the
[Hugging Face dataset](https://huggingface.co/datasets/mriusero/DeFi-Protocol-Data-on-Ethereum-2023-2024)
(pipeline flow in [`docs/markdown/etl_pipeline_flow.md`](docs/markdown/etl_pipeline_flow.md)).

<table>
  <tr>
    <td><img src="docs/graphics/network/protocols_network_with_legend.png" alt="Addresses and protocols network"></td>
    <td><img src="src/frontend/layouts/pictures/trends_analysis/type_tx_by_month.png" alt="Transactions per protocol type by month"></td>
  </tr>
</table>

Stablecoins carry most of the activity; the number of users, and the share of DEX and lending, grow over the period.
Transactions scale almost linearly with users: activity per user is stable.

## Clustering

1. **Features**: 62 per address, covering activity, protocol and interaction types, diversity, amounts sent and
   received, gas, timing and market exposure ([`docs/markdown/features.md`](docs/markdown/features.md)).
2. **Dimensions**: PCA down to 28 components, which keep 99.99966 % of the variance (the six sigma threshold).
3. **Model**: K-means, number of clusters checked with the elbow method, hyperparameters tuned with Optuna.
   HDBSCAN was tried and set aside.

**Result: 4 clusters**, silhouette 0.76 and Davies-Bouldin 0.36 (silhouette on a 10,000-address sample).

| Cluster | Share | What the data shows |
|---|---|---|
| 0 | 29.2 % | addresses that only send, almost all through stablecoins |
| 1 | 40.8 % | addresses that both send and receive, the most active group |
| 2 | 2.3 % | lending users: every address in it has used Aave |
| 3 | 27.7 % | addresses that only receive, mostly stablecoins |

The split follows transaction direction and protocol type more than investor profiles: most addresses touch a
single protocol (median diversity of 1), which makes the groups easy to separate.

## Address report

For any address, the app (run locally, see below) ranks 20 indicators (activity, fee efficiency, diversity, market exposure, risk) against
its cluster and against all users, then generates a written report with `llama-3.3-70b-versatile`: strengths,
weaknesses and recommendations.

## Known limitations

Amounts are converted from base units to ETH with 18 decimals for every token, while USDT and USDC use 6: their
amounts come out 10^12 times too small. A few transfers also carry the maximum uint256 value (2^256 - 1), which
shows up as about 10^59 ETH. Counts, protocols and timing are unaffected; amount-based features should be read with care.

## Run

Requires Python 3.12 and [uv](https://docs.astral.sh/uv/).

```bash
git clone https://github.com/mriusero/defi-user-behavior-clustering
cd defi-user-behavior-clustering
uv sync
uv run streamlit run app.py
```

or with Docker:

```bash
docker build -t defi-behavior-app .
docker run -p 8501:8501 defi-behavior-app
```

Stack: Python, pandas, Dask, MongoDB, scikit-learn, Optuna, Groq, Streamlit, Docker, GitHub Actions (CI/CD to Hugging Face Spaces).

MIT License.
