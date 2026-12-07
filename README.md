# coolmath-project
title: "Coolmath Games: Scraping & Analysis Project"
author: "Ayva"
date: 11/25/26
format:
  html:
    toc: true
    code-fold: show
    embed-resources: true
jupyter: python3
execute:
  warning: false
---

## 1. ## Overview

**Research question: What types of games dominate Coolmath Games' most popular titles, and do category or page features relate to a game's popularity ranking?

**Why it matters: Coolmath Games is one of the most widely used browser game sites for students. Understanding which game types rank highest shows what players value, such as quick skill challenges versus slower logic puzzles.

**Approach: I started with a seed dataset of 50 top-ranked games, each with a rank and category labels. I built a rate-limited scraper to enrich it with page metadata (descriptions and keywords), then analyzed the combined data with pandas and matplotlib.

```{python}
import hashlib, json, re, time
from pathlib import Path
from urllib import robotparser
from urllib.parse import urljoin, urlparse

import matplotlib.pyplot as plt
import pandas as pd
import requests
from bs4 import BeautifulSoup

RUN_SCRAPE = False   
LISTING_URL = "https://www.coolmathgames.com/0-popular"  
LIMIT = 50
DELAY = 1.5          # seconds between requests
USER_AGENT = "Coursework-Scraper/1.0 (student project; contact: your_email@nd.edu)"
BASE = "https://www.coolmathgames.com"
LINK_PATTERN = re.compile(r"^/0-[a-z0-9\-]+$") 

DATA, CACHE, FIG = Path("data"), Path("data/raw_html"), Path("figures")
for p in (DATA, CACHE, FIG):
    p.mkdir(parents=True, exist_ok=True)

plt.rcParams.update({"figure.dpi": 110, "axes.spines.top": False, "axes.spines.right": False})
```

## 2. Seed dataset

The 50 games with rank and category labels (from the original table).

```{python}
df = pd.read_csv(DATA / "games_seed.csv")
df.head(10)
```

## 3. Scrape

>  `https://www.coolmathgames.com/robots.txt` 

```{python}
session = requests.Session()
session.headers.update({"User-Agent": USER_AGENT})
rp = robotparser.RobotFileParser()
rp.set_url(urljoin(BASE, "/robots.txt"))

def fetch(url):
    """Fetch with robots check, disk cache, and rate limiting."""
    if not rp.can_fetch(USER_AGENT, url):
        print(f"[robots.txt disallows] {url}")
        return None
    path = CACHE / (hashlib.md5(url.encode()).hexdigest() + ".html")
    if path.exists():
        return path.read_text(encoding="utf-8")
    time.sleep(DELAY)
    r = session.get(url, timeout=20)
    if r.status_code != 200:
        print(f"[{r.status_code}] {url}")
        return None
    path.write_text(r.text, encoding="utf-8")
    return r.text

def collect_game_links(html):
    soup = BeautifulSoup(html, "html.parser")
    links = {urljoin(BASE, urlparse(a["href"]).path)
             for a in soup.find_all("a", href=True)
             if LINK_PATTERN.match(urlparse(a["href"]).path)}
    return sorted(links)

def parse_game_page(html, url):
    soup = BeautifulSoup(html, "html.parser")
    def meta(**attrs):
        t = soup.find("meta", attrs=attrs)
        return t["content"].strip() if t and t.get("content") else None
    title = meta(property="og:title") or (soup.title.string.strip() if soup.title else None)
    desc = meta(name="description") or meta(property="og:description")
    kw = meta(name="keywords")
    for s in soup.find_all("script", type="application/ld+json"):
        try:
            d = json.loads(s.string or "")
        except json.JSONDecodeError:
            continue
        if isinstance(d, dict):
            title, desc = title or d.get("name"), desc or d.get("description")
    if title:
        title = re.split(r"\s[-|]\s", title)[0].strip()
    return {"url": url, "scraped_title": title, "description": desc,
            "keywords": kw, "description_length": len(desc) if desc else None}

# Offline sanity check of the parser (no internet needed)
test_html = '<meta property="og:title" content="Run 3 - Coolmath Games"><meta name="description" content="Run through space.">'
parse_game_page(test_html, "test")
```

```{python}
enriched_path = DATA / "games_enriched.csv"

if RUN_SCRAPE:
    rp.read()
    listing = fetch(LISTING_URL)
    links = collect_game_links(listing)[:LIMIT] if listing else []
    print(f"Found {len(links)} candidate game links")
    rows = []
    for i, url in enumerate(links, 1):
        html = fetch(url)
        if html:
            rows.append(parse_game_page(html, url))
            print(f"[{i}/{len(links)}] {rows[-1]['scraped_title']}")
    scraped = pd.DataFrame(rows)
    scraped.to_csv(DATA / "games_scraped.csv", index=False)
    seed = df.copy()
    seed["key"] = seed["game_title"].str.lower().str.strip()
    scraped["key"] = scraped["scraped_title"].str.lower().str.strip()
    merged = seed.merge(scraped.drop(columns="scraped_title"), on="key", how="left").drop(columns="key")
    merged.to_csv(enriched_path, index=False)
    print(f"Matched {merged['url'].notna().sum()} of {len(seed)} games")

# Use enriched data if it exists, otherwise the seed
df = pd.read_csv(enriched_path) if enriched_path.exists() else pd.read_csv(DATA / "games_seed.csv")
print("Using", "enriched" if enriched_path.exists() else "seed", "data:", df.shape)
```

## 4. Analysis & visuals

### Games per primary category

```{python}
counts = df["primary_category"].value_counts().sort_values()
fig, ax = plt.subplots(figsize=(7, 4))
bars = ax.barh(counts.index, counts.values, color="#0C2340")
ax.bar_label(bars, padding=3)
ax.set_xlabel("Number of games")
ax.set_title("Top 50 Coolmath Games by Primary Category")
fig.tight_layout(); fig.savefig(FIG / "1_primary_category_counts.png"); plt.show()
```

### Primary vs. secondary category

```{python}
pivot = pd.crosstab(df["primary_category"], df["secondary_category"])
fig, ax = plt.subplots(figsize=(10, 4.5))
im = ax.imshow(pivot.values, cmap="Blues")
ax.set_xticks(range(len(pivot.columns)), pivot.columns, rotation=60, ha="right")
ax.set_yticks(range(len(pivot.index)), pivot.index)
for i in range(pivot.shape[0]):
    for j in range(pivot.shape[1]):
        if pivot.values[i, j]:
            ax.text(j, i, pivot.values[i, j], ha="center", va="center",
                    color="white" if pivot.values[i, j] > 2 else "black")
ax.set_title("Primary vs. Secondary Category")
fig.colorbar(im, ax=ax, label="Games")
fig.tight_layout(); fig.savefig(FIG / "2_category_heatmap.png"); plt.show()
```

### Average popularity rank by category

Lower rank = more popular

```{python}
avg_rank = df.groupby("primary_category")["rank"].agg(["mean", "count"]).sort_values("mean")
fig, ax = plt.subplots(figsize=(7, 4))
bars = ax.bar(avg_rank.index, avg_rank["mean"], color="#C99700")
ax.bar_label(bars, labels=[f"{m:.0f} (n={n})" for m, n in zip(avg_rank["mean"], avg_rank["count"])],
             padding=3, fontsize=8)
ax.set_ylabel("Average rank (lower = more popular)")
ax.set_title("Average Popularity Rank by Category")
plt.setp(ax.get_xticklabels(), rotation=45, ha="right")
fig.tight_layout(); fig.savefig(FIG / "3_avg_rank_by_category.png"); plt.show()
```

### Description length vs. rank 

```{python}
if "description_length" in df.columns and df["description_length"].notna().sum() >= 5:
    sub = df.dropna(subset=["description_length"])
    fig, ax = plt.subplots(figsize=(7, 4))
    ax.scatter(sub["rank"], sub["description_length"], color="#0C2340", alpha=0.8)
    ax.set_xlabel("Popularity rank"); ax.set_ylabel("Description length (characters)")
    ax.set_title("Description Length vs. Popularity Rank")
    fig.tight_layout(); fig.savefig(FIG / "4_description_vs_rank.png"); plt.show()
else:
    print("No scraped descriptions yet. Set RUN_SCRAPE = True in section 1 and re-run.")
```

## 5. Takeaways

```{python}
top = df["core_category"].value_counts().head(3)
print("Most common core categories:")
print(top.to_string())
```
**Takeaway:** The largest single cell is Logic/Puzzle (7 games), followed by Skill/Platformer (5). Most categories are concentrated in a few secondary types, which suggests players gravitate toward a small set of familiar formats.
