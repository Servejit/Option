# OPTION DATA

Standalone Python + Streamlit option-chain dashboard.

## Run locally

```bash
pip install -r requirements.txt
streamlit run app.py
```

Upload an exchange-format option-chain CSV from the sidebar. The dashboard provides the option-chain table, OI and volume analysis, potential OI levels, PCR and a cautious signal snapshot.

## Deploy on Streamlit Community Cloud

1. Open this repository in Streamlit Community Cloud.
2. Select the `main` branch and `app.py` as the entry point.
3. Deploy.
4. Upload an option-chain CSV in the dashboard sidebar.

No login, Supabase, paid API or automatic polling is included. Refresh is manual by uploading a new CSV. Underlying stock-price integration is intentionally deferred.
