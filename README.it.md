# Tracker prezzi integratori

[English](README.md) | **Italiano**

Backend Python che ogni giorno controlla i prezzi degli integratori su alcuni negozi online italiani. Salva lo storico dei prezzi in SQLite e manda un messaggio su Telegram quando un prodotto cala di prezzo o raggiunge il prezzo target impostato nella wishlist.

Negozi: Tsunami Nutrition, Bulk, MyProtein, Prozis.
Categorie: proteine in polvere, barrette proteiche, BCAA, creatina, pre-workout.

## Funzionalità

- Scraping giornaliero a un orario configurabile (APScheduler)
- Storico prezzi, con variazioni giorno per giorno e "flash sale" (prodotti calati oltre una certa soglia nelle ultime 24 ore)
- Wishlist con prezzo target per ogni prodotto
- API REST con FastAPI, pensate per essere usate da un'app mobile
- Grafico PNG dell'andamento del prezzo per ogni prodotto
- Bot Telegram con `/start`, `/stop`, `/status`, `/flash` e `/help`

## Tecnologie

Python, FastAPI, Uvicorn, APScheduler, SQLite, requests / curl_cffi + BeautifulSoup, matplotlib, Telegram Bot API. Deploy su Render.

## Struttura del progetto

| File | Contenuto |
| --- | --- |
| `app.py` | App FastAPI, job giornaliero, endpoint di amministrazione |
| `scraper.py` | Configurazione dei negozi (URL, selettori CSS) e logica di scraping |
| `database.py` | Schema SQLite e query |
| `notifiche.py` | Bot Telegram e avvisi |
| `main.py` | Interfaccia desktop fatta con Flet, per consultare i dati in locale |

## Avvio in locale

```bash
pip install -r requirements.txt
export ADMIN_SECRET=cambiami
uvicorn app:app --reload
```

Le API girano su `http://localhost:8000` e la documentazione interattiva è su `/docs`. Il database (`integratori.db`) viene creato al primo avvio.

Per l'interfaccia desktop:

```bash
pip install flet
python main.py
```

## Configurazione

| Variabile | Default | Descrizione |
| --- | --- | --- |
| `ADMIN_SECRET` | nessuno | Obbligatoria. Protegge gli endpoint di amministrazione, senza l'app non parte |
| `BULK_API_KEY` | vuota | Bulk viene letto tramite le sue API. Senza chiave viene saltato |
| `UPDATE_HOUR` | `3` | Ora dell'aggiornamento giornaliero (ora del server) |
| `FLASH_SOGLIA` | `20` | Calo in % per considerare un prodotto in flash sale |
| `SOGLIA_FLASH_SALE` | `20` | La stessa soglia, usata dal bot Telegram |
| `TELEGRAM_BOT_TOKEN` | vuota | Token del bot |
| `TELEGRAM_CHAT_ID` | vuota | Chat predefinita per le notifiche |
| `TELEGRAM_POLL_SECONDS` | `60` | Ogni quanto il bot controlla i comandi |
| `TELEGRAM_FLASH_DIGEST_MAX_ITEMS` | `8` | Numero massimo di prodotti nel riepilogo flash sale |

## API

| Metodo | Endpoint | Descrizione |
| --- | --- | --- |
| GET | `/` | Stato, ultimo e prossimo aggiornamento |
| GET | `/api/negozi`, `/api/categorie` | Negozi e categorie supportati |
| GET | `/api/prodotti/{negozio}/{categoria}` | Prodotti di una categoria |
| GET | `/api/offerte?soglia=&negozio=` | Prodotti scontati almeno del `soglia`% |
| GET | `/api/flash?soglia=20&ore=24` | Cali di prezzo recenti |
| GET | `/api/storico/{negozio}/{nome}` | Storico prezzi di un prodotto |
| GET | `/api/grafico/{negozio}/{nome}?limite=30` | Grafico del prezzo (PNG) |
| GET / POST / DELETE | `/api/wishlist` | Legge, aggiunge, rimuove prodotti dalla wishlist |
| GET / POST | `/api/aggiorna?secret=` | Avvia subito un aggiornamento (admin) |
| GET / POST | `/api/telegram/test?secret=` | Invia un messaggio di prova (admin) |

## Deploy

`render.yaml` crea un web service con un disco persistente da 1 GB per il file SQLite e genera `ADMIN_SECRET` in automatico. Le variabili di Telegram e `BULK_API_KEY` vanno aggiunte dalla dashboard di Render.

## Note

Lo scraping dipende dall'HTML di ogni negozio, quindi quando un sito cambia layout i selettori in `scraper.py` vanno aggiornati. È un progetto personale, nato per uso mio.
