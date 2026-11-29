<p align="center">
  <img src="imgs/ddumplogo.png" alt="darkdump" width="320" />
</p>

# darkdump

A small Python OSINT CLI that searches **[Ahmia](https://ahmia.fi/)** for a keyword,
lists the matching `.onion` sites, and (optionally) fetches each one through Tor
to pull out text, keywords, metadata, emails, document links and images.

It is a research/learning tool for looking at how clearnet-visible Tor index
content is structured. It is not a crawler and it is not a search engine of its own —
all discovery comes from Ahmia's HTML results page.

---

## Requirements

| | |
|---|---|
| Python | 3.8+ |
| Packages | see `requirements.txt` (`requests`, `PySocks`, `beautifulsoup4`, `nltk`, `textblob`, `termcolor`) |
| Tor | **Only needed for `--scrape`.** A local Tor daemon with SOCKS on `127.0.0.1:9050` |

`PySocks` is required for the `socks5h://` proxy — without it `requests` raises
`Missing dependencies for SOCKS support`.

The script downloads the NLTK `stopwords`, `punkt` and `punkt_tab` corpora on
startup. On a machine with no network access that step silently no-ops and
keyword extraction will fail later.

---

## Install

```bash
git clone https://github.com/matrixlolz/darkdump-matrix.git
cd darkdump-matrix
python3 -m pip install -r requirements.txt
python3 darkdump.py --help
```

---

## Tor setup (only for `--scrape`)

Searching Ahmia and listing results works over the normal internet. Fetching a
`.onion` page does not — that request goes through a local Tor SOCKS proxy.

```bash
# Debian / Kali / Ubuntu
sudo apt install tor

# macOS
brew install tor
```

Point Tor's SOCKS port at 9050 (the default in `darkdump.py`). No control-port
password is used by this script — it only needs the SOCKS proxy, so the
`ControlPort`/`HashedControlPassword` settings some guides mention are optional.

```bash
sudo systemctl start tor        # Linux
brew services start tor         # macOS
```

Verify it works before scraping:

```bash
curl --socks5-hostname 127.0.0.1:9050 https://check.torproject.org/api/ip
```

---

## Usage

```bash
python3 darkdump.py -q "<query>" [-a N] [-s] [-p] [-i]
```

| Flag | Meaning |
|---|---|
| `-q`, `--query` | Keyword or phrase to search Ahmia for (required) |
| `-a`, `--amount` | How many results to process (default `10`) |
| `-s`, `--scrape` | Fetch each `.onion` result and analyse its content (requires Tor) |
| `-p`, `--proxy` | Route scraping through the Tor SOCKS proxy. **Requires `-s`** |
| `-i`, `--images` | Collect images and write a local HTML gallery. **Requires `-s`** |
| `-v`, `--version` | Print the version (`3`) |

`-p` and `-i` are rejected on their own — the script exits with an error and
prints help, because there is nothing to proxy or scrape without `-s`.

### Examples

```bash
# Just list 25 onion links for a query (no Tor needed)
python3 darkdump.py -q "marketplaces" -a 25

# List 10 results, then scrape each one over Tor
python3 darkdump.py -q "hacking" -a 10 -s -p

# Scrape and also build image galleries
python3 darkdump.py -q "free movies" -a 15 -s -p -i
```

### What scraping prints

For every reachable site: title, Ahmia description, onion URL, top keywords
(frequency-filtered, stopwords removed), TextBlob sentiment (polarity /
subjectivity), `<meta>` tags, number of links, any email addresses it finds, any
links ending in a document/media extension (`.pdf`, `.docx`, `.zip`, `.iso`,
`.exe`, …), and — with `-i` — the path to the generated gallery.

Galleries are written to `dd_scrape_image_dump/<sanitised-url>.html` next to
where you ran the script, and reference the images by URL (nothing is
downloaded).

Unreachable sites are reported as `Dead onion, skipping...` and the loop
continues.

---

## Project structure

```
darkdump-matrix/
├── darkdump.py          # CLI entry point: arg parsing, Ahmia search, scraping
├── banner/banner.py     # ASCII banner (termcolor, falls back to plain print)
├── headers/agents.py    # list of User-Agent strings
├── imgs/ddumplogo.png   # logo
├── requirements.txt
├── README.md
└── LICENSE              # MIT
```

---

## Notes & limitations

- **It depends entirely on Ahmia's HTML.** Results are read from
  `#ahmiaResultsPage` → `li.result` → `cite`/`a`/`p`. Ahmia changing its markup
  breaks the script with `Error in fetching Ahmia.fi: ...` and it exits cleanly.
- **Ahmia rate-limits and blocks.** If you get an empty or failed search, wait
  and retry rather than looping.
- **`.onion` sites are slow and frequently dead.** Requests have a hard timeout
  (25 s for sites, 20 s for the Ahmia search) so a dead onion costs you up to
  25 seconds each.
- **Image collection only builds a gallery.** It does not download the image
  files; it writes an HTML page pointing at them.
- **Sentiment analysis is not intelligence.** TextBlob's polarity score on a
  scraped page is a lexical heuristic, not an assessment of the site.
- **Keyword extraction depends on NLTK corpora being present** (downloaded on
  first run — network required).

## Ethical notice

The developer is not responsible for misuse of this data-gathering tool. Do not
use darkdump to access sites that host activity illegal under your jurisdiction.
Only scrape infrastructure you are authorised to test.

## License

MIT — see [LICENSE](LICENSE). Copyright (c) Matrix.
