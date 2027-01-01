# Information Retrieval System — Streamlit Prototype

An early-stage Python project exploring information retrieval through a Streamlit interface. The current `app.py` provides the initial application page and header; the application is a prototype, not a production-ready search service.

## Repository structure

- `app.py` — Streamlit entry point.
- `src/` — project source directory.
- `research/` — research and exploratory work.
- `requirements.txt` — Python dependencies.
- `setup.py` — package configuration.
- `.devcontainer/` — development environment configuration.

## Running locally

Create a Python virtual environment and install the dependencies.

```bash
pip install -r requirements.txt
streamlit run app.py
```

Review the environment configuration before running the app. Keep API credentials and other secrets in a local, ignored environment file rather than committing them to version control.

## Author

[Thejani Perera](https://github.com/ThejaniPerera)
