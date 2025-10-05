# PROJECT_PLAN.md

## 🎯 Objectif
Développement d'une IA de trading multi-actifs (actions, indices, crypto, FX, commodities), 
capable d'analyser en temps réel les marchés financiers et les news pour prédire les mouvements à venir.  
Le bot doit s'entraîner sur 3 ans de données (cours + news), puis passer en paper trading et enfin en trading live, 
avec gestion stricte du risque.

---

## 🏗️ Architecture générale

```
[Data Sources] → [Ingestion] → [Normalization] → [Feature Store]
       |                  |
       |                  └──→ [NLP Pipeline (News → Events)]
       |                  
       └──→ [Asset Graph] → [Graph Features]

[Features] → [Models: Event2Return, Nowcast Seq, GNN] → [Ensemble] 
            → [Backtest Engine] → [Paper Trading] → [Live OMS]
                                    │
                               [Risk Engine]
                                    │
                               [Monitoring/Dashboards]
```

---

## 📂 Arborescence du repo

```
ai-trader/
├── configs/
│   ├── data.yaml
│   ├── features.yaml
│   ├── training.yaml
│   ├── strategy.yaml
│   └── backtest.yaml
├── data_pipelines/
│   ├── ingest_market.py
│   ├── ingest_news.py
│   └── normalize.py
├── nlp/
│   ├── sentiment_model.py
│   ├── event_tagger.py
│   └── entity_linking.py
├── graphs/
│   ├── build_asset_graph.py
│   └── graph_features.py
├── features/
│   ├── timeseries_features.py
│   ├── nlp_features.py
│   └── graph_features.py
├── models/
│   ├── event2return/
│   ├── nowcast_seq/
│   ├── gnn_spillover/
│   ├── vol_impact/
│   └── ensemble/
├── backtest/
│   ├── engine.py
│   ├── cost_models.py
│   └── scenarios/
├── oms/
│   ├── paper/
│   └── live/
├── risk/
│   ├── risk_engine.py
│   └── monitors.py
├── dashboards/
│   ├── grafana/
│   └── streamlit/
├── scripts/
│   ├── train_all.sh
│   ├── run_backtest.sh
│   └── run_paper.sh
└── README.md
```

---

## ⚙️ Configs YAML

### `data.yaml`
```yaml
market_data:
  sources:
    - name: binance
      symbols: [BTCUSDT, ETHUSDT]
      intervals: [1m, 5m, 1h]
    - name: yahoo
      symbols: [AAPL, NVDA, DAX, CAC40]
      intervals: [1m, 5m, 1h, 1d]

news_data:
  sources:
    - name: cryptopanic
      type: rss
    - name: bloomberg
      type: api
    - name: reuters
      type: scraper
  storage:
    raw: "s3://ai-trader/raw/news/"
    clean: "s3://ai-trader/clean/news/"
```

### `features.yaml`
```yaml
horizons: [60, 300, 1800, 7200, 86400]  # 1m, 5m, 30m, 2h, 1d

windows:
  - 5
  - 20
  - 60
  - 240

technical_features:
  - returns
  - volatility
  - rsi
  - orderbook_imbalance

nlp_features:
  - sentiment
  - event_type
  - novelty
  - source_reliability

graph_features:
  - centrality
  - pagerank
  - shock_diffusion
```

### `training.yaml`
```yaml
models:
  event2return:
    type: transformer
    pretrained: finbert
    learning_rate: 3e-5
    epochs: 10
    batch_size: 64

  nowcast_seq:
    type: temporal_transformer
    layers: 4
    hidden_dim: 256
    dropout: 0.1
    epochs: 20

  gnn_spillover:
    type: graph_attention
    layers: 3
    hidden_dim: 128
```

### `strategy.yaml`
```yaml
trade_threshold: 0.6
max_leverage: 2.0
vol_target_annual: 0.12

sizing:
  method: volatility_target
  kelly_fraction: 0.3

risk_limits:
  max_intraday_drawdown: -0.03
  max_daily_drawdown: -0.05
  data_stale_seconds: 10
```

### `backtest.yaml`
```yaml
period:
  start: "2022-01-01"
  end: "2025-01-01"

costs:
  commission: 0.0004
  slippage: 0.0002
  funding: true

metrics:
  - sharpe
  - sortino
  - max_drawdown
  - hit_rate
  - pnl
```

---

## 📜 Règles de codage

1. Chaque script doit pouvoir être lancé avec :
   ```
   python script.py --config configs/<fichier>.yaml
   ```
2. Tous les timestamps en **UTC** uniquement.  
3. Pas de valeurs codées en dur (seulement via YAML).  
4. Secrets/API keys dans un fichier `.env` (non versionné).  
5. Logging standard : `[INFO]`, `[WARN]`, `[ERROR]`.  

---

## 🧪 Roadmap

- **Phase 1 (Data + Backtest)**  
  - Ingestion marché & news  
  - Normalisation UTC + dédup  
  - Backtest minimal  

- **Phase 2 (NLP + Graphes)**  
  - Pipeline sentiment & event tagging  
  - Graphe inter-actifs  

- **Phase 3 (Modèles avancés)**  
  - Event2Return  
  - Nowcasting séquentiel  
  - GNN spillovers  
  - Ensemble  

- **Phase 4 (Paper Trading)**  
  - OMS démo  
  - Risk engine v0  
  - Monitoring  

- **Phase 5 (Live Trading)**  
  - Exécution réelle  
  - Kill-switches & surveillance  

---

## 📌 Progression (à mettre à jour)

- [x] Repo initialisé avec arborescence + configs  
- [ ] Ingestion marché  
- [ ] Ingestion news  
- [ ] Normalisation  
- [ ] Backtest engine  
- [ ] Modèles NLP  
- [ ] Graphe inter-actifs  
- [ ] Fusion modèles  
- [ ] Paper trading  
- [ ] Live trading  
