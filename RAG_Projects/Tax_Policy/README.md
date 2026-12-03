# Tax Policy RAG Assistant

## Deploy on Streamlit Community Cloud

This app lives in a subdirectory of the repository. In Streamlit Community Cloud, create an app with:

- **Repository:** `sharmaraja/RAG_Projects`
- **Branch:** `main`
- **Main file path:** `RAG_Projects/Tax_Policy/code/streamlit_app.py`

The repository-root `requirements.txt` is provided so Streamlit Cloud installs the app dependencies during deployment. Do not select `RAG_Projects/Tax_Policy/README.md` or another project file as the app entry point.

In the app's **Settings → Secrets**, add your Groq API key using TOML syntax:

```toml
GROQ_API_KEY = "your-groq-api-key"
```

Optionally choose a Groq model by adding `GROQ_MODEL = "..."` in the same Secrets section. Never commit API keys to the repository.

The app and its data paths are resolved relative to `streamlit_app.py`, not the Cloud process's current working directory. The PDF and persisted Chroma index are included in this repository. If you update the PDFs or rebuild the index, run `python code/ingest.py` from `RAG_Projects/Tax_Policy` and commit the updated `chroma_db` contents.

## Run locally

From `RAG_Projects/Tax_Policy`:

```bash
python -m pip install -r requirements.txt
python code/ingest.py
python -m streamlit run code/streamlit_app.py
```

Set `GROQ_API_KEY` in a local `.env` file in `RAG_Projects/Tax_Policy`. The app defaults to Groq's `openai/gpt-oss-120b` model; optionally set `GROQ_MODEL` to another model available to your Groq account.

Policy PDF files belong in `RAG_Projects/Tax_Policy/Data/`.
