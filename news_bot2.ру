import feedparser
import requests
import json
import os

RSS_URL = "https://ria.ru/export/rss2/archive/index.xml"
BOT_TOKEN = "9032576422:AAHv1DNHkGICUkgU_HT4uBd1NAteRJHWNFA"
CHAT_ID = "@rianovostimsk"
SEEN_FILE = "seen_news2.json"

def load_seen():
    if os.path.exists(SEEN_FILE):
        with open(SEEN_FILE, "r", encoding="utf-8") as f:
            return set(json.load(f))
    return set()

def save_seen(seen):
    with open(SEEN_FILE, "w", encoding="utf-8") as f:
        json.dump(list(seen), f, ensure_ascii=False)

def send_telegram(text):
    url = f"https://api.telegram.org/bot{BOT_TOKEN}/sendMessage"
    data = {"chat_id": CHAT_ID, "text": text}
    r = requests.post(url, data=data)
    if r.status_code != 200:
        print("Ошибка отправки:", r.text)

def main():
    seen = load_seen()
    feed = feedparser.parse(RSS_URL)
    for entry in feed.entries:
        title = entry.title
        link = entry.link
        if link in seen:
            continue
        text = f"⚠️ {title}\n\nНовости России - @rianovostimsk"
        send_telegram(text)
        print("Отправлено:", title)
        seen.add(link)
    save_seen(seen)

if __name__ == "__main__":
    main()
