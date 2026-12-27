# email_scraper

A small Python HTML-crawling and email-pattern extraction exercise using `requests` and `BeautifulSoup` (`lxml`).

> **Authorized use only:** Run this script only against sites you own or have explicit permission to crawl, and respect robots.txt and rate limits.

## What it does

- Prompts for a starting URL and crawls up to 99 links using a breadth-first `deque`.
- Extracts email-shaped strings matching a regular expression from each fetched HTML response and prints unique matches.

## Requirements & usage

```bash
pip install requests beautifulsoup4 lxml
python email-scarper.py
```

*(The original script filename `email-scarper.py` is kept as-is to preserve repo history.)*

## Known limitations

- No domain scoping (the crawler can follow external `<a href>` links off the starting host).
- No request timeout, rate limiting, or non-HTML content-type check.
- Regex matches email-*shaped* strings (including image filenames or false positives like `foo@bar.png` or `user@2x.jpg`) rather than verified mailboxes.
- Hardcoded cap of 100 iterations (`if count == 100: break`).
