# Web Scraping Project - ShopClues

## Overview
This project demonstrates web scraping using Python. It extracts product data from ShopClues, processes it, and saves it in CSV files. The project showcases data extraction, cleaning, and storage techniques for e-commerce product data.

---

## Files Included
- `shopclues_web_scrapping.ipynb` - Jupyter Notebook containing the web scraping code and analysis.  
- `shopclues.csv` - Original scraped data from ShopClues.  
- `shopclues_cleaned.csv` - Cleaned and processed version of the data for analysis.  

---

## Features
- Scrapes product details like name, price, ratings, discounts, shipping info, and more.  
- Saves scraped data into CSV format for easy use.  
- Demonstrates basic data cleaning techniques.

---

## Data Columns
The CSV files contain the following columns:

| Column Name   | Description |
|---------------|-------------|
| `titles`      | Product names |
| `new_prices`  | Current prices of products |
| `old_prices`  | Original prices before discount |
| `ratings`     | Customer ratings of products |
| `discounts`   | Discount percentage or amount |
| `shippings`   | Shipping cost or details |

---

## Requirements
- Python 3.x  
- Libraries:
  - `requests`
  - `BeautifulSoup4`
  - `pandas`
  - `numpy`

Install the required libraries using:
bash/VS Code/Jupyter Notebook 

pip install pandas as pd 

**⚠️ Reminder:** ShopClues may block repeated scraping requests, which can cause errors in the code. If this happens, you might not be able to run the scraper successfully. Use responsibly and avoid overloading the website.  

---

### Notes
- Ensure you have a stable internet connection while running the scraper.  
- Respect the website's scraping policies and avoid overloading their server.  
- The project is for **educational purposes only** and should not be used for commercial scraping.  


