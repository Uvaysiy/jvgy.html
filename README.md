pip install requests beautifulsoup4 flask

from flask import Flask, render_template_string
import requests
from bs4 import BeautifulSoup
from datetime import datetime

app = Flask(__name__)

def get_kun_uz():
    news_list = []
    try:
        url = "https://kun.uz/news"
        response = requests.get(url, timeout=10)
        soup = BeautifulSoup(response.text, 'html.parser')
        
        for item in soup.select('.news-lists__item')[:7]:
            title_elem = item.select_one('.news-lists__title')
            link_elem = item.select_one('a')
            if title_elem and link_elem:
                title = title_elem.text.strip()
                link = "https://kun.uz" + link_elem.get('href')
                news_list.append({'title': title, 'link': link, 'source': 'kun.uz'})
    except Exception as e:
        news_list.append({'title': f"Xato: {e}", 'link': '#', 'source': 'kun.uz'})
    return news_list

def get_gazeta_uz():
    news_list = []
    try:
        url = "https://gazeta.uz/oz/"
        response = requests.get(url, timeout=10)
        soup = BeautifulSoup(response.text, 'html.parser')
        
        for item in soup.select('.block-views-blockfrontpage-block-1 .views-row')[:7]:
            title_elem = item.select_one('.title a')
            if title_elem:
                title = title_elem.text.strip()
                link = title_elem.get('href')
                if link and not link.startswith('http'):
                    link = "https://gazeta.uz" + link
                news_list.append({'title': title, 'link': link, 'source': 'gazeta.uz'})
    except Exception as e:
        news_list.append({'title': f"Xato: {e}", 'link': '#', 'source': 'gazeta.uz'})
    return news_list

def get_daryo_uz():
    news_list = []
    try:
        url = "https://daryo.uz/category/jamiyat/"
        response = requests.get(url, timeout=10)
        soup = BeautifulSoup(response.text, 'html.parser')
        
        for item in soup.select('.post-item')[:7]:
            title_elem = item.select_one('.post-title a')
            if title_elem:
                title = title_elem.text.strip()
                link = title_elem.get('href')
                news_list.append({'title': title, 'link': link, 'source': 'daryo.uz'})
    except Exception as e:
        news_list.append({'title': f"Xato: {e}", 'link': '#', 'source': 'daryo.uz'})
    return news_list

HTML_TEMPLATE = """
<!DOCTYPE html>
<html lang="uz">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>O‘zbekiston yangiliklari</title>
    <style>
        * { margin: 0; padding: 0; box-sizing: border-box; }
        body { font-family: Arial, sans-serif; background: #f5f5f5; padding: 20px; }
        h1 { text-align: center; margin-bottom: 20px; color: #1a5f7a; }
        .last-update { text-align: center; color: #666; margin-bottom: 30px; font-size: 14px; }
        .news-container { max-width: 1000px; margin: 0 auto; }
        .source-block { background: white; border-radius: 10px; margin-bottom: 25px; box-shadow: 0 2px 5px rgba(0,0,0,0.1); }
        .source-title { background: #1a5f7a; color: white; padding: 12px 20px; border-radius: 10px 10px 0 0; font-size: 20px; }
        .news-item { padding: 12px 20px; border-bottom: 1px solid #eee; }
        .news-item:last-child { border-bottom: none; }
        .news-item a { text-decoration: none; color: #333; font-size: 16px; display: block; }
        .news-item a:hover { color: #1a5f7a; text-decoration: underline; }
        .footer { text-align: center; margin-top: 30px; color: #999; font-size: 12px; }
    </style>
</head>
<body>
    <div class="news-container">
        <h1>📰 O‘zbekiston yangiliklari</h1>
        <div class="last-update">So‘nggi yangilanish: {{ update_time }}</div>
        
        <div class="source-block">
            <div class="source-title">🇺🇿 kun.uz</div>
            {% for news in kun_news %}
            <div class="news-item">
                <a href="{{ news.link }}" target="_blank">{{ news.title }}</a>
            </div>
            {% endfor %}
        </div>
        
        <div class="source-block">
            <div class="source-title">📰 gazeta.uz</div>
            {% for news in gazeta_news %}
            <div class="news-item">
                <a href="{{ news.link }}" target="_blank">{{ news.title }}</a>
            </div>
            {% endfor %}
        </div>
        
        <div class="source-block">
            <div class="source-title">📌 daryo.uz</div>
            {% for news in daryo_news %}
            <div class="news-item">
                <a href="{{ news.link }}" target="_blank">{{ news.title }}</a>
            </div>
            {% endfor %}
        </div>
        
        <div class="footer">
            Barcha yangiliklar manbalarga havola qilingan holda ko‘rsatilmoqda.
        </div>
    </div>
</body>
</html>
"""

@app.route('/')
def index():
    kun_news = get_kun_uz()
    gazeta_news = get_gazeta_uz()
    daryo_news = get_daryo_uz()
    update_time = datetime.now().strftime("%Y-%m-%d %H:%M:%S")
    
    return render_template_string(HTML_TEMPLATE, 
                                  kun_news=kun_news,
                                  gazeta_news=gazeta_news,
                                  daryo_news=daryo_news,
                                  update_time=update_time)

if __name__ == '__main__':
    app.run(debug=True, host='0.0.0.0', port=5000)
