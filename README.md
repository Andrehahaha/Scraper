# Supplement price tracker

**English** | [Italiano](README.it.md)

Python backend that checks supplement prices on a few Italian online stores every day. It keeps the price history in SQLite and sends a Telegram message when a product drops in price or reaches the target price set in the wishlist.

Stores: Tsunami Nutrition, Bulk, MyProtein, Prozis.
Categories: protein powder, protein bars, BCAA, creatine, pre-workout.

## Features

- Daily scraping at a configurable hour (APScheduler)
- Price history, with day-to-day changes and "flash sales" (prices that dropped by more than a threshold in the last 24 hours)
- Wishlist with a target price per product
- REST API with FastAPI, meant to be used by a mobile app
- PNG price chart for each product
- Telegram bot with `/start`, `/stop`, `/status`, `/flash` and `/help`

## Tech stack

Python, FastAPI, Uvicorn, APScheduler, SQLite, requests / curl_cffi + BeautifulSoup, matplotlib, Telegram Bot API. Deployed on Render.

## Project structure

| File | Contents |
| --- | --- |
| `app.py` | FastAPI app, daily job, admin endpoints |
| `scraper.py` | Store configuration (URLs, CSS selectors) and scraping logic |
| `database.py` | SQLite schema and queries |
| `notifiche.py` | Telegram bot and alerts |
| `main.py` | Desktop GUI made with Flet, to browse the data locally |

## Running locally

```bash
pip install -r requirements.txt
export ADMIN_SECRET=change-me
uvicorn app:app --reload
```

The API runs on `http://localhost:8000`, and the interactive docs are at `/docs`. The database (`integratori.db`) is created on first start.

To use the desktop GUI:

```bash
pip install flet
python main.py
```

## Configuration

| Variable | Default | Description |
| --- | --- | --- |
| `ADMIN_SECRET` | none | Required. Protects the admin endpoints, the app won't start without it |
| `BULK_API_KEY` | empty | Bulk is scraped through its API. Without a key it's skipped |
| `UPDATE_HOUR` | `3` | Hour of the daily update (server time) |
| `FLASH_SOGLIA` | `20` | % drop needed to count as a flash sale |
| `SOGLIA_FLASH_SALE` | `20` | Same threshold, used by the Telegram bot |
| `TELEGRAM_BOT_TOKEN` | empty | Bot token |
| `TELEGRAM_CHAT_ID` | empty | Default chat for notifications |
| `TELEGRAM_POLL_SECONDS` | `60` | How often the bot checks for commands |
| `TELEGRAM_FLASH_DIGEST_MAX_ITEMS` | `8` | Max products in the flash sale summary |

## API

| Method | Endpoint | Description |
| --- | --- | --- |
| GET | `/` | Status, last and next update |
| GET | `/api/negozi`, `/api/categorie` | Supported stores and categories |
| GET | `/api/prodotti/{negozio}/{categoria}` | Products in a category |
| GET | `/api/offerte?soglia=&negozio=` | Products discounted by at least `soglia`% |
| GET | `/api/flash?soglia=20&ore=24` | Recent price drops |
| GET | `/api/storico/{negozio}/{nome}` | Price history of a product |
| GET | `/api/grafico/{negozio}/{nome}?limite=30` | Price chart (PNG) |
| GET / POST / DELETE | `/api/wishlist` | Read, add, remove wishlist items |
| GET / POST | `/api/aggiorna?secret=` | Start an update now (admin) |
| GET / POST | `/api/telegram/test?secret=` | Send a test message (admin) |

## Deploy

`render.yaml` creates a web service with a 1 GB persistent disk for the SQLite file and generates `ADMIN_SECRET` automatically. The Telegram variables and `BULK_API_KEY` have to be added from the Render dashboard.

## Notes

Scraping depends on the HTML of each store, so when a site changes its layout the selectors in `scraper.py` need to be updated. It's a personal project, made for my own use.
