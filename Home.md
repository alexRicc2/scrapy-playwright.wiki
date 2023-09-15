# SHEIN JS Scraper

## What it is and a quick description

Project to scrape all products from SHEIN and save the data in a database, the data scraped also includes product's reviews

## How it was developed

The scraper is built with scrapy python framekwork combined with playwright headless browser to run javascript while scraping, the project requires a VPS to run in the cloud, we're currently using an AWS EC2 linux machine connected with ScrapeOPS dashboard to manage our spider, the data is currently being saved in firestore database. 

## How to run it locally

### Minimal requirements 
- python > 3.8
- linux enviroment
1. Clone the repository
```
  git clone git@github.com:The-SEO-Hustler/scrapy-shein.git
```
2. Create a python virtual enviroment.
```
  python3 -m venv venv
```
3. Activate python virtual enviroment
```
 source venv/bin/activate
```
4. Install the project's required packages. 
```
  pip install -r requirements.txt
```
5. Install playwright headless browser 
```
  playwright install
```
6. See list of availables spiders
```
  scrapy list
```
7. Run a spider
```
 scrapy crawl 'name-of-spider' -O data.json
```

Show an example of what happens after runing this script

## How to run the spider in the cloud

1. Access the scrapeops dashboard

## Troubleshooting

in a new linux enviroment, playwright might need to install some dependencies, (declare those) 

## How the code works 

### scraping a category page
The scrapy spider must start with an list of categories URLs, the spider will scrape these categories going through every page and in each page, the spider gets every single product listed in the page, and for each product the spider makes a new request to its page.



### scraping product data

