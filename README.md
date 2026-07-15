# Orbixal Synthetic Market Snapshot Dataset — Direct QA 01

This small synthetic dataset is intended only for manual QA of Orbixal dataset publishing, build, visibility, library, and marketplace flows.

## Contents

- `market_snapshot.csv`: 30 synthetic daily observations for three fictional tickers.
- `manifest.yaml`: Orbixal marketplace dataset manifest.

## Schema

| Column | Type | Description |
| --- | --- | --- |
| `date` | date | Observation date in `YYYY-MM-DD` format. |
| `ticker` | string | Fictional ticker used for QA. |
| `open` | decimal | Synthetic opening price. |
| `high` | decimal | Synthetic daily high. |
| `low` | decimal | Synthetic daily low. |
| `close` | decimal | Synthetic closing price. |
| `volume` | integer | Synthetic traded volume. |
| `sentiment` | string | Synthetic label: `positive`, `neutral`, or `negative`. |

## Important

All values and tickers are synthetic. This dataset is not investment data and must not be used for financial decisions.
