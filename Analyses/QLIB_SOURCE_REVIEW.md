# Qlib — source review (README and benchmark documentation)

**Reviewed scope:** fork README and `examples/benchmarks/README.md`, plus GitHub code-search references to model and RL modules. This is a documentation-level review, not a full source audit or independent benchmark reproduction.

## What the project is

Qlib is an open-source quantitative research framework. Its documented workflow covers data processing, feature/alpha research, model training, evaluation, portfolio simulation, and research tooling. It is a framework, not one single ML model.

## ML methods named in the repository

The benchmark documentation and model zoo reference:

- **Tree/boosting:** LightGBM, XGBoost, CatBoost, DoubleEnsemble.
- **Feed-forward/tabular:** Linear, MLP, TabNet.
- **Sequence/deep learning:** LSTM, GRU, ALSTM, TCN, TFT, Transformer, Localformer.
- **Specialized time-series / cross-sectional models:** SFM, TRA, TCTS, IGMTF, HIST, KRNN, AdaRNN, ADD, Sandwich, GATs.
- **Meta-learning:** MetaModel / data-selection components; the README also mentions DDG-DA.
- **Reinforcement learning:** a framework and examples for simulated order-execution environments.

Presence in documentation or a benchmark table does not prove that every model is installed, compatible with the current environment, or reproducible in this fork.

## Datasets and evaluation

The benchmark README describes Alpha158 and Alpha360 datasets, with results for Chinese A-share / CSI300 data. It reports signal metrics (IC, ICIR, Rank IC, Rank ICIR) and portfolio-simulation metrics (annualized return, information ratio, maximum drawdown). It says the table values are means and standard deviations over 20 random-seed runs.

Important qualifications:

1. Those are repository-reported historical benchmark results, not independently reproduced results.
2. The documentation notes limited resources for implementing and tuning models.
3. Alpha158 uses engineered features; Alpha360 uses more raw price/volume information.
4. Results are dataset-, market-, period-, workflow-, and configuration-dependent. They should not be transferred to other instruments or timeframes.
5. A backtest is vulnerable to leakage, survivorship bias, data snooping, unrealistic costs, and regime changes unless carefully controlled.

## Code locations identified

- `examples/benchmarks/` — model benchmark workflows and configurations.
- `qlib/model/meta/` and `qlib/contrib/meta/data_selection/` — meta-learning/data-selection components.
- `qlib/rl/` — reinforcement-learning framework and simulated environments.
- `docs/component/model.rst` — forecast model documentation.
- `docs/component/rl/` — RL framework and quick-start documentation.

## Safety and compatibility notes

The current README includes an unreleased source-change warning about restricted artifact loading and configuration migration. Before running a checkout, match the documentation to its exact commit/tag and review the artifact migration guide. Do not blindly enable trusted loading for unknown serialized artifacts or local Python imports.

## Recommended educational validation checklist

- Pin the exact commit, Python version, and dependency lock.
- Use a small public, properly licensed offline dataset.
- Split chronologically; fit preprocessing only on training data.
- Use a simple baseline before deep models.
- Check for look-ahead leakage and label alignment.
- Report metrics on a held-out period and repeat across seeds.
- Keep model-quality claims separate from portfolio/backtest metrics.

## Conclusion

Qlib is the strongest ML-research candidate in the currently reviewed batch because it documents a broad model zoo and an end-to-end research framework. The most useful next source-level inspection targets are the LightGBM, LSTM/GRU, Transformer/Localformer, and DoubleEnsemble benchmark implementations, followed by tests and configuration files. This review does not assess or recommend any real-world financial activity.
