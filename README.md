# 💧 Paani Alert

A Streamlit app, with a Roman Urdu interface, for reporting water and drainage problems in Karachi.

**Live app:** https://paani-alert.streamlit.app/

> This is a demo. Department routing and response deadlines are placeholders, so verify who is actually responsible before real use. If there is a risk to life, call emergency services instead of waiting for the app.

## Features

- **Report a problem:** leak, no water, sewage overflow or flooded street, with a photo, address, map location and optional voice note or text note
- **AI urgency check:** Gemini rates urgency (Low, Medium, High) and gives a short reason and safety tip
- **Duplicate detection:** an open report of the same type within 100 m can be confirmed instead of filed again
- **Tracking:** ticket status and history, WhatsApp sharing, complaint download and reopening of fixed reports
- **Map:** filters by type and status, hotspot heatmap and warning circles around open High urgency reports
- **Alerts:** nearby High urgency reports and a rain warning based on the Open-Meteo forecast
- **Tanker queue:** request a tanker and see the queue (waiting times are demo estimates)
- **Profile:** your reports, points and a leaderboard
- **Staff dashboard:** priority queue, status updates, "after" photo for fixed issues, email, CSV export and tanker delivery updates

## Run locally

```bash
pip install streamlit folium streamlit-folium streamlit-js-eval google-genai pillow pandas
streamlit run paani_alert.py
```

## Configuration

Set these as environment variables, or as Secrets on Streamlit Community Cloud.

| Name | Purpose |
|---|---|
| `GEMINI_API_KEY` | AI urgency check |
| `GEMINI_MODEL` | Optional, defaults to `gemini-flash-latest` |
| `ADMIN_PIN` | Staff code entered when creating a staff account. Use a long random value |
| `SMTP_HOST`, `SMTP_USER`, `SMTP_PASS` | Optional, for email over SSL on port 465 |
| `DEPT_EMAIL` | Optional, address that receives complaints |

If the AI check fails, the report is saved with Medium urgency. If email fails, the report is still saved.

Never commit keys or passwords to the repository.

## Response targets (demo)

| Urgency | Target |
|---|---|
| High | 6 hours |
| Medium | 24 hours |
| Low | 72 hours |

## Known limitations

- Data is stored in a local SQLite file (`paani_max.db`). On Streamlit Community Cloud it may be lost on a restart or redeploy.
- Any logged-in user can view every report, including its photo, address and location.
- There is no limit on login or registration attempts.
