# 🕷️ Book Web Crawler using Scrapy

A **CrawlSpider-based web crawler** built with **Scrapy** to crawl the *Books to Scrape* website and extract book details such as **title, price, and availability**.
This project demonstrates automated link-following using `Rule` and `LinkExtractor`.

---

## 🚀 Features

* Uses **Scrapy CrawlSpider** for automatic crawling
* Follows category and product links intelligently
* Extracts:

  * Book title
  * Price
  * Availability status
* Supports export to JSON / CSV / XML
* Clean and minimal spider logic

---


## 🛠️ Requirements

* Python **3.8+**
* Scrapy

Install Scrapy:

```bash
pip install scrapy
```

---

## 🕸️ Spider Details

* **Spider Name:** `Thecrawler`
* **Base URL:** [https://books.toscrape.com/](https://books.toscrape.com/)
* **Allowed Domain:** `toscrape.com`

### Crawling Rules

* Follows **category pages** automatically
* Visits **individual book pages** and extracts data

```python
Rule(LinkExtractor(allow="catalogue/category"))
Rule(LinkExtractor(allow="catalogue", deny="category"), callback="parse_item")
```

---

## 📊 Extracted Data

Each crawled book yields the following structure:

```json
{
  "title": "A Light in the Attic",
  "price": "£51.77",
  "availability": "In stock (22 available)"
}
```

---

## ▶️ How to Run

Navigate to the project directory and run:

```bash
scrapy crawl Thecrawler
```

Save output to a file:

```bash
scrapy crawl Thecrawler -o books.json
```

Supported formats:

* JSON
* CSV
* XML

---

## 🧠 How It Works

1. Starts crawling from the homepage
2. Automatically follows category links
3. Visits each book detail page
4. Extracts book data using CSS selectors
5. Outputs structured data

---

## ⚠️ Disclaimer

This crawler is built for **learning and educational purposes only**.
Please respect:

* `robots.txt`
* Website Terms of Service
* Ethical web scraping practices

---


## 🤝 Contributing

Contributions are welcome:

1. Fork the repository
2. Create a new branch
3. Commit your changes
4. Open a Pull Request

---

Happy Crawling 🕸️
