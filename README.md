# Urban Company 90-Day Repeat — Streamlit Deployment Pack

This repository contains **two independent Streamlit apps** that can both be deployed for free on **Streamlit Community Cloud** from a single GitHub repository (giving you two separate public URLs for your submission form):

1. `discovery_engine/app.py` -> **AI Discovery Engine** (Deliverable 1)
2. `mvp_homepulse/app.py` -> **Deployed AI-Native MVP: HomePulse AI** (Deliverable 3)

## Zero-Config Ready
Both apps work 100% out-of-the-box with **zero API keys required** (mentors can click and test immediately).
Optionally, you can add `GEMINI_API_KEY = "your-key"` under **App Settings -> Secrets** in Streamlit Cloud to enable live Gemini 2.5 Flash reasoning alongside the built-in deterministic engine.

## 5-Minute Deployment Steps on Streamlit Community Cloud
1. Create a new **public** GitHub repository (e.g., `uc-90day-repeat-ai`).
2. Upload all files from this folder preserving the exact directory structure (`requirements.txt`, `discovery_engine/app.py`, `mvp_homepulse/app.py`).
3. Go to [share.streamlit.io](https://share.streamlit.io/) and sign in with GitHub.
4. Click **Create app -> Deploy a public app from GitHub**:
   - **App 1 (AI Discovery Engine):** Main file path = `discovery_engine/app.py` -> Deploy -> Copy URL.
   - **App 2 (Deployed AI-Native MVP):** Click **Create app** again using the same repo -> Main file path = `mvp_homepulse/app.py` -> Deploy -> Copy URL.
