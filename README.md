# Sarun Saji

Full Stack Developer in Aalborg, Denmark · Python, Kotlin, AI integrations

I work as a full stack developer at [Spotipo](https://www.spotipo.com), where I built the production MCP server that lets customers query their WiFi data from Claude and ChatGPT. Before moving to Denmark I spent seven years in Dubai building backend systems.

Outside work I build and run [Voxly AI Keyboard](https://play.google.com/store/apps/details?id=com.ss.voxly) on my own. It's a voice keyboard for Android in 24 languages, live on Google Play. I also enjoy the ML side of things: I trained an on-device next-word model in PyTorch (about 10M parameters, around 8 ms per keystroke) and a LightGBM model that forecasts Danish power prices.

## Spotipo

Spotipo provides guest WiFi and analytics for venues. I joined as an intern in September 2026 and moved to a full-time role in December. I built the company's MCP server, which is in production with OAuth 2.1 sign-in, the same role-based access as the dashboard, and write access for guest accounts and vouchers. Day to day: Python, Flask, SQLAlchemy, MySQL, Redis and Celery.

## Voxly AI Keyboard

An Android keyboard you can talk to. Hold the mic, speak in any of 24 languages, and it types the text into whatever app you're in. 13 of those languages get a full keyboard in their own script.

- **App:** Kotlin keyboard with swipe typing, themes and Play billing
- **Backend:** FastAPI on my own server, with CI/CD through GitHub Actions
- **On-device model:** English next-word prediction trained in PyTorch, int8, ~8 ms per keystroke

The code is private because it's a paid app. Try it on [Google Play](https://play.google.com/store/apps/details?id=com.ss.voxly) or read more at [voxlykeys.com](https://voxlykeys.com).

## Public projects

- [danish-power-data-pipeline](https://github.com/SarunSaji31/danish-power-data-pipeline): Dagster and TimescaleDB pipeline for the Danish electricity market, about 31.8M rows of prices, forecasts, CO₂ and consumption data. A LightGBM model predicts the next day's hourly prices before the auction closes. Live dashboard at [etl.sarunsaji.com](https://etl.sarunsaji.com).
- [unifi-captive-portal](https://github.com/SarunSaji31/unifi-captive-portal): a Flask and MySQL captive portal for UniFi guest WiFi, running in Docker.
- [cabincrew_trips_automation](https://github.com/SarunSaji31/cabincrew_trips_automation): Django and Pandas tool that turns cabin crew Excel rosters into trip reports.
- [n8n-personal-assistant](https://github.com/SarunSaji31/n8n-personal-assistant): an n8n agent that handles my calendar, email and Telegram messages.

I also run a self-hosted RAG system (FastAPI, ChromaDB, Gemini) at [rag.sarunsaji.com](https://rag.sarunsaji.com). Write-ups of other projects are on [my portfolio](https://sarunsaji.com).

## Tools I use most

**Languages & frameworks:** Python (FastAPI, Flask, Django), Kotlin and Android<br>
**Data:** PostgreSQL, TimescaleDB, MySQL, Redis, Dagster<br>
**ML:** PyTorch, LightGBM<br>
**Infra:** Docker, Nginx, GitHub Actions, n8n

## Contact

[sarunsaji.com](https://sarunsaji.com) · [LinkedIn](https://www.linkedin.com/in/sarun-saji-523b54169) · info@sarunsaji.com
