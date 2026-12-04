# Sarun Saji

Full Stack Developer at Spotipo in Aalborg, Denmark. Before that I spent seven years in Dubai building backend systems and internal tools.

## What I'm working on

At Spotipo (guest WiFi and analytics for venues) I built the company's MCP server, which lets customers ask AI assistants like Claude and ChatGPT about their WiFi data. It's in production with OAuth 2.1 sign-in, the same role-based access as the dashboard, and write access for guest accounts and vouchers. I joined as an intern in September 2026 and moved to a full-time role in December. Most days that means Python, Flask, SQLAlchemy, MySQL, Redis and Celery.

In my own time I run Voxly AI Keyboard, an Android keyboard you can talk to. Hold the mic, speak in any of 24 languages, and it types the text into whatever app you're in, in the language you picked. Thirteen of those languages get a full keyboard in their own script. I built all of it myself: the Kotlin keyboard, a FastAPI backend on my own server, Play billing, CI/CD, and an English next-word model I trained in PyTorch that runs on the phone (about 10M parameters, int8, around 8 ms per keystroke). The code is private because it's a paid app, but you can get it on [Google Play](https://play.google.com/store/apps/details?id=com.ss.voxly) or read more at [voxlykeys.com](https://voxlykeys.com).

## Public projects

- [danish-power-data-pipeline](https://github.com/SarunSaji31/danish-power-data-pipeline): Dagster and TimescaleDB pipeline for the Danish electricity market, about 31.8M rows of prices, forecasts, CO₂ and consumption data. A LightGBM model predicts the next day's hourly prices before the auction closes. Live dashboard at [etl.sarunsaji.com](https://etl.sarunsaji.com).
- [unifi-captive-portal](https://github.com/SarunSaji31/unifi-captive-portal): a small Flask and MySQL captive portal for UniFi guest WiFi.
- [ml-projects](https://github.com/SarunSaji31/ml-projects): PyTorch notebooks I wrote while learning, starting from linear regression.
- [n8n-personal-assistant](https://github.com/SarunSaji31/n8n-personal-assistant): an n8n agent that handles my calendar, email and Telegram messages.
- [cabincrew_trips_automation](https://github.com/SarunSaji31/cabincrew_trips_automation): Django and Pandas tool that turns cabin crew Excel rosters into trip reports.

I also run a self-hosted RAG system (FastAPI, ChromaDB, Gemini) at [rag.sarunsaji.com](https://rag.sarunsaji.com), and there are write-ups of a few other projects on [my portfolio](https://sarunsaji.com).

## Tools I use most

Python (FastAPI, Flask, Django), Kotlin and Android, PostgreSQL and TimescaleDB, MySQL, Redis, Docker, Nginx, GitHub Actions, Dagster, PyTorch, LightGBM and n8n.

## Contact

[sarunsaji.com](https://sarunsaji.com) · [LinkedIn](https://www.linkedin.com/in/sarun-saji-523b54169) · info@sarunsaji.com
