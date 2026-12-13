# Crypto Price Scraper

A small full-stack app that scrapes live cryptocurrency prices from [Forbes' crypto prices page](https://www.forbes.com/digital-assets/crypto-prices/) and shows them in a table.

- **Backend (`backend/`)**: Python. `web_scraper.py` downloads the page with `requests`, finds the price table with BeautifulSoup, and turns its header and top rows into clean data. `fast_api.py` serves it at `GET /get_crypto`.
- **Frontend (`crypto-vue/`)**: Vue 3 + Vite. Loads the data with axios, renders the table, and has a **Refresh Crypto Data** button.

Scrapers depend on the page they read: if Forbes changes its table markup, the selector in `web_scraper.py` needs updating.

## Run it locally

The backend and frontend run separately.

**Backend**

```bash
cd backend
pip install -r requirements.txt
python3 -m uvicorn fast_api:app --reload
```

**Frontend**

```bash
cd crypto-vue
npm install
npm run dev
```

If the backend isn't running, the page shows only the refresh button.

## Tech

Python, FastAPI, requests, BeautifulSoup, Vue 3, Vite, axios.
