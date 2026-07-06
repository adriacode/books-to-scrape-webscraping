# 📚 Books to Scrape – Web Scraping Project

A web scraping project built with Python that extracts book information from the **Books to Scrape** website and structures the collected data for analysis.

---

## 🎯 Objective

Extract book data from all books available on the website, including:

- Title
- Price
- Rating
- Stock Availability

---

## 📂 Project Structure

```text
books-to-scrape/
│
├── notebook.ipynb
├── scraped_books.csv
├── README.md
└── requirements.txt
```

---

## 🌐 Data Source

- https://books.toscrape.com/

---

## 🛠️ Technologies

- Python
- Requests
- BeautifulSoup (bs4)
- Pandas
- Jupyter Notebook

---

## ⚙️ Workflow

1. Send HTTP requests to the website.
2. Parse the HTML structure of each page.
3. Navigate through all pages using dynamic pagination.
4. Extract book information.
5. Clean and transform the collected data.
6. Store the results in a Pandas DataFrame.
7. Export the dataset to a CSV file.

---

## 📊 Dataset

| Column | Description |
|---------|-------------|
| `title` | Book title |
| `price` | Book price |
| `rating` | Rating (1–5) |
| `availability` | Stock availability |

---

## 💾 Output

The project generates the following file:

- `scraped_books.csv`

---

## 🚀 Results

Successfully scraped data from approximately **1,000 books** across all available pages.

---

## 📄 License

This project is licensed under the MIT License.

---

## 📌 Disclaimer

This project was developed for educational purposes to practice web scraping, data extraction, and data processing using Python.
