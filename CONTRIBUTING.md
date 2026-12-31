# Contributing

Thanks for your interest in this project. It combines a graph neural network
(GCN) model with supply-chain / FX data and a Streamlit interface
(`streamlit_app.py`).

## Getting started

1. Clone the repository:
   `git clone https://github.com/aaryansingh1618/gnn_supply_chain.git`
2. Create a virtual environment and install dependencies:
   `pip install -r requirements.txt`
3. Run the app locally:
   `streamlit run streamlit_app.py`

## Before you commit

- Keep changes small and focused; one logical change per commit.
- Do not commit API keys, tokens, `.env` files, or personal data.
- Large generated outputs (model checkpoints, backtest CSVs, logs) should not
  be added unless they are needed to reproduce a result; explain why in the
  commit message.
- If you change model or training code (`src/`, `train_script.py`,
  `train_script_fx.py`), note what changed and how you verified it.
- Update the README if setup, data format, or usage changes.

## Reporting issues

Open an issue with a clear title, steps to reproduce, and the error output
(with any secrets or personal data removed).
