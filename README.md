# eBay iPhone Price Scraper

Collects iPhone listings from eBay UK every hour, works out what each listing actually is
(model, storage, colour, condition) and saves the data to Google Cloud Storage. It's the data
collection half of my eBay price project – the analysis and dashboard are in
[ebay-price-analysis](https://github.com/luke-malone/ebay-price-analysis).

**Tech:** Python · Playwright · OpenAI API · GitHub Actions · Google Cloud Storage

## How it works

```
eBay UK search ──▶ scraper.py ──▶ classifier.py ──▶ JSON files ──▶ Google Cloud Storage
   (Playwright)                   regex first,                       (one folder per run)
                                  GPT for unclear titles
```

1. **Scrape** – `src/scraper.py` uses Playwright (a headless browser) to load eBay UK search results
   page by page and pull out the title, price, link and item ID for each listing.
2. **Classify** – `src/classifier.py` works out the iPhone model, storage, colour and battery health
   from the title using regular expressions. Titles that are too messy for the regex are sent to an
   OpenAI model instead, so the API is only used when it's actually needed.
3. **Filter** – each listing is marked as *price eligible* or not (e.g. cases, boxes, parts-only
   listings and bundles are excluded so they don't mess up the price data).
4. **Upload** – a GitHub Actions workflow ran this every hour and uploaded the results to a Cloud
   Storage bucket, logging in with Workload Identity Federation (no stored Google keys).

## Output

Each run produces:

| File | Contents |
|---|---|
| `classified.json` | every listing with its extracted details |
| `python_handled.json` / `gpt_handled.json` | which listings were classified by regex vs GPT |
| `price_eligible.json` | listings that are actual phones and safe to use for price analysis |
| `price_ineligible.json` | everything that got filtered out, and why |

## Running it locally

```bash
python -m venv .venv
.venv\Scripts\activate             # Mac/Linux: source .venv/bin/activate
pip install -r requirements.txt
playwright install chromium

set OPENAI_API_KEY=your-key        # Mac/Linux: export OPENAI_API_KEY=your-key
python main.py                     # results go in output/
```

Tests: `python -m unittest discover tests`

## What I learned

- Browser automation with Playwright and dealing with pages that change layout
- Combining cheap rule-based code with an LLM only for the hard cases
- Scheduling jobs with GitHub Actions and authenticating to Google Cloud without storing keys

## Known issues / next steps

- The hourly job is turned off for now – a lot of runs failed because eBay blocks automated browsers.
  The plan is to switch to eBay's official Browse API, which is more reliable and within eBay's rules.
- The regex classifier doesn't spot damage yet (e.g. "cracked screen"), so a few damaged phones get through.
- Add more tests for the classifier functions.

> This was built for learning purposes. Please check eBay's terms before scraping, and use their
> official API for anything beyond personal experiments.
