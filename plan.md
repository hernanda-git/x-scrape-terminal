a complete browserless solution for you.

The original x-scrape-cdp relies on a real Chrome instance + Playwright + CDP (that's why you have to launch Chrome manually and keep it running).

We can replace everything with a pure-terminal, HTTP-only scraper using twscrape — the most actively maintained browserless X/Twitter scraper in 2026. It uses the same internal GraphQL endpoints the website uses, but with httpx (no browser, no Playwright, no CDP, no Chrome).

It keeps all the good parts of your original project:

- YAML config (targets, schedule, storage, webhook)
- Continuous listener with random jitter
- Deduplication via seen_ids.json
- Append-only posts.jsonl
- Rich terminal output
- Webhook notifications

1. One-time setup (terminal only)

# 1. Clone your original repo (or just create a new folder)
git clone https://github.com/hernanda-git/x-scrape-cdp.git x-scrape-terminal
cd x-scrape-terminal

# 2. Create venv and install dependencies
python -m venv .venv
source .venv/bin/activate  # Windows: .venv\Scripts\activate
pip install twscrape pyyaml rich aiohttp

# 3. (Optional but recommended) keep your existing config folder
#    → config/default.yaml will be reused

2. Add your X account(s) — only once

Run this once (it saves cookies in accounts.db forever):

# CLI way (easiest)
twscrape add_account <username> <password> <email> <email_pass>

# Then login all accounts
twscrape login_all

(If you already have cookies from your browser, you can paste them too — see twscrape docs.)

After this step, no browser is ever needed again.

3. The new terminal-only script

Create a new file x_scrape_terminal.py in the root:

import asyncio
import json
import random
from datetime import datetime
from pathlib import Path
import aiohttp
import yaml
from rich.console import Console
from rich.table import Table
from twscrape import API, gather
from twscrape.models import Tweet

console = Console()

CONFIG_PATH = Path("config/default.yaml")
DATA_DIR = Path("data")
DATA_DIR.mkdir(exist_ok=True)

SEEN_IDS_PATH = DATA_DIR / "seen_ids.json"
POSTS_PATH = DATA_DIR / "posts.jsonl"

async def load_config():
    if CONFIG_PATH.exists():
        with open(CONFIG_PATH) as f:
            return yaml.safe_load(f)
    return {
        "targets": ["elonmusk"],
        "schedule": {"interval_seconds_min": 240, "interval_seconds_max": 600},
        "storage": {"reset_on_change": True},
        "notify": {"webhook": {"enabled": False, "url": ""}}
    }

async def load_seen_ids():
    if SEEN_IDS_PATH.exists():
        with open(SEEN_IDS_PATH) as f:
            return set(json.load(f))
    return set()

async def save_seen_ids(seen):
    with open(SEEN_IDS_PATH, "w") as f:
        json.dump(list(seen), f)

def tweet_to_dict(tweet: Tweet) -> dict:
    return {
        "id": str(tweet.id),
        "url": tweet.url,
        "date": tweet.date.isoformat(),
        "user": {
            "username": tweet.user.username,
            "displayname": tweet.user.displayname,
            "id": str(tweet.user.id),
        },
        "text": tweet.rawContent,
        "likeCount": tweet.likeCount,
        "retweetCount": tweet.retweetCount,
        "replyCount": tweet.replyCount,
        "quoteCount": tweet.quoteCount,
        "viewCount": tweet.viewCount,
        "media": [m.url for m in tweet.media] if hasattr(tweet, "media") else [],
        "isReply": tweet.inReplyTo is not None,
        "isQuote": tweet.quotedTweet is not None,
    }

async def send_webhook(url: str, new_posts: list[dict]):
    if not url:
        return
    async with aiohttp.ClientSession() as session:
        await session.post(url, json={"posts": new_posts, "count": len(new_posts)})

async def main():
    config = await load_config()
    targets = config.get("targets", [])
    min_interval = config.get("schedule", {}).get("interval_seconds_min", 240)
    max_interval = config.get("schedule", {}).get("interval_seconds_max", 600)
    webhook_url = (
        config.get("notify", {}).get("webhook", {}).get("url")
        if config.get("notify", {}).get("webhook", {}).get("enabled")
        else None
    )

    api = API()
    await api.pool.login_all()

    seen = await load_seen_ids()
    console.print("[bold green]x-scrape-terminal started[/bold green] — browserless mode")

    while True:
        new_posts = []
        start_time = datetime.now()

        table = Table(title=f"Scrape cycle — {start_time.strftime('%H:%M:%S')}")
        table.add_column("Target")
        table.add_column("New posts")
        table.add_column("Status")

        for handle in targets:
            try:
                user = await api.user_by_login(handle)
                tweets: list[Tweet] = await gather(api.user_tweets(user.id, limit=20))

                batch = []
                for t in tweets:
                    if str(t.id) not in seen:
                        seen.add(str(t.id))
                        batch.append(tweet_to_dict(t))

                if batch:
                    new_posts.extend(batch)
                    with open(POSTS_PATH, "a", encoding="utf-8") as f:
                        for p in batch:
                            f.write(json.dumps(p, ensure_ascii=False) + "\n")

                table.add_row(handle, str(len(batch)), "[green]OK[/green]")
            except Exception as e:
                table.add_row(handle, "0", f"[red]Error: {e}[/red]")

        await save_seen_ids(seen)

        if new_posts and webhook_url:
            await send_webhook(webhook_url, new_posts)

        console.print(table)
        console.print(
            f"[dim]Total new posts this cycle: {len(new_posts)} | Next check in {min_interval}-{max_interval}s[/dim]\n"
        )

        await asyncio.sleep(random.randint(min_interval, max_interval))

if __name__ == "__main__":
    asyncio.run(main())

4. How to run (100% terminal)

# One-time (if you want to match your original config)
python x_scrape_terminal.py

# Or with your custom config (same as original)
python x_scrape_terminal.py   # it reads config/default.yaml automatically

Stop with Ctrl+C.

Benefits vs original x-scrape-cdp

- No Chrome, no Playwright, no CDP, no launch_chrome.sh
- Much lighter on resources
- Still fully authenticated (uses your real account cookies)
- Same output format (posts.jsonl + seen_ids.json)
- Same config + webhook + random schedule
- Works forever in a screen/tmux session