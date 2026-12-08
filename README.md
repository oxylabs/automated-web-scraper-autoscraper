[![Oxylabs promo code](https://raw.githubusercontent.com/oxylabs/product-integrations/refs/heads/master/Affiliate-Universal-1090x275.png)](https://oxylabs.io/pages/gitoxy?utm_source=github&utm_medium=referral&utm_content=automated-web-scraper-autoscraper&utm_campaign=banner&groupid=877)

<p align="left">
  <a href="https://oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=automated-web-scraper-autoscraper&utm_campaign=banner&groupid=877"><img src="https://img.shields.io/badge/%F0%9F%9A%80_Get_Started-FF6B35?style=for-the-badge" alt="Get started"></a>
  <a href="https://developers.oxylabs.io/products/web-api?utm_source=github&utm_medium=referral&utm_content=automated-web-scraper-autoscraper&utm_campaign=banner&groupid=877"><img src="https://img.shields.io/badge/%F0%9F%93%9A_Documentation-4A90E2?style=for-the-badge" alt="Documentation"></a>
  <a href="https://dashboard.oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=automated-web-scraper-autoscraper&utm_campaign=banner&groupid=877"><img src="https://img.shields.io/badge/%F0%9F%93%8A_Dashboard-2EA44F?style=for-the-badge" alt="Dashboard"></a>
  <a href="https://discord.gg/Pds3gBmKMH"><img src="https://img.shields.io/badge/%F0%9F%92%AC_Discord-5865F2?style=for-the-badge" alt="Discord"></a>
  <a href="https://www.youtube.com/@oxylabs"><img src="https://img.shields.io/badge/%E2%96%B6%EF%B8%8F_YouTube-FF0000?style=for-the-badge" alt="YouTube"></a>
</p>

# Automated Web Scraper With Python AutoScraper

This tutorial will show you how to automate your web scraping processes using AutoScaper – one of the several Python web scraping libraries available. 

Check out a more detailed tutorial on [our blog](https://oxylabs.io/blog/automated-web-scraper-autoscraper?utm_source=github&utm_medium=referral&utm_content=automated-web-scraper-autoscraper&groupid=877).

* [Methods to install AutoScraper](#methods-to-install-autoscraper)
  * [Scraping products with AutoScraper](#scraping-products-with-autoscraper)
    + [Scraping product category URLs](#scraping-product-category-urls)
    + [Scraping product information from a single webpage](#scraping-product-information-from-a-single-webpage)
    + [Scraping all the products on a specific category](#scraping-all-the-products-on-a-specific-category)
  * [How to use AutoScraper with proxies](#how-to-use-autoscraper-with-proxies)
  * [Saving and loading an AutoScraper model](#saving-and-loading-an-autoscraper-model)
* [What is AutoScraper?](#what-is-autoscraper)
* [Practical use cases](#practical-use-cases)
* [Why choose Oxylabs?](#why-choose-oxylabs)
* [FAQ](#faq)
* [Learn more](#learn-more)
* [Contacts](#contacts)

## What is AutoScraper?

AutoScraper is a Python library that builds a scraper from examples instead of selectors. You give it
a URL and a few sample values you want from the page; it works out where they live in the markup and
produces a model that pulls the same fields from similar pages.

For the autoscraper Python workflow that means no XPath or CSS written by hand, and a model you can
save to disk and reload later. The trade-off is the usual one: the model depends on the page's
structure staying put, and on your requests being served in the first place — which is why the proxy
section below matters as soon as the job runs more than once.

## Methods to install AutoScraper

First things first, let’s install the AutoScraper library. There are actually several ways to install and use this library, but for this tutorial, we’re going to use the Python package index (PyPI) repository using the following pip command:

```pip install autoscraper```

## Scraping products with AutoScraper

This section showcases an example to auto scrape public data with the AutoScraper module in Python using the [Oxylabs Scraping Sandbox](https://sandbox.oxylabs.io/products?_gl=1*10z7xfg*_gcl_au*NzUxMjYzNDQ4LjE3MjY1NzMwNjc.) website as a target.

The target website has three thousand products in different categories. 

### Scraping product category URLs

Now, if you want to scrape the links to the category pages, you can do it with the following trivial code:

```
from autoscraper import AutoScraper

UrlToScrape = "https://sandbox.oxylabs.io/products"

WantedList = [
    "https://sandbox.oxylabs.io/products/category/nintendo",
    "https://sandbox.oxylabs.io/products/category/dreamcast"
]

Scraper = AutoScraper()
data = Scraper.build(UrlToScrape, wanted_list=WantedList)
print(data)
```

Note that the Oxylabs Sandbox uses JavaScript to load some elements dynamically, such as the category buttons. Since AutoScraper doesn’t support JavaScript rendering, you won’t be able to scrape all category links. For instance, you can access the “Xbox platform” category but not the subcategories inside it.

With that in mind, the code above first imports AutoScraper from the autoscraper library. Then, we provide the URL from which we want to scrape the information in the ```UrlToScrape```. 

The ```WantedList``` assigns sample data that we want to scrape from the given subject URL. To get the category page links from the target page, you need to provide two example URLs to the ```WantedList```. One link is a data sample of a JavaScript-rendered category button, while another link is a data sample of a static category button that doesn’t have any subcategories. Try running the code with only one category URL in the ```WantedList``` to see the difference.

The AutoScraper() creates an AutoScraper object to initiate different functions of the autoscraper library. The Scraper.build() method scrapes the data similar to the ```WantedList``` from the target URL.

After executing the Python script above, the ```data``` list will have the category page links available at https://sandbox.oxylabs.io/products. The output of the script should look like this: 

```['https://sandbox.oxylabs.io/products/category/nintendo', 'https://sandbox.oxylabs.io/products/category/xbox-platform', 'https://sandbox.oxylabs.io/products/category/playstation-platform', 'https://sandbox.oxylabs.io/products/category/dreamcast', 'https://sandbox.oxylabs.io/products/category/pc', 'https://sandbox.oxylabs.io/products/category/stadia']```

### Scraping product information from a single webpage

Say that we want to get the title of the product along with its price; we can train and build an AutoScraper model as follows:

```
from autoscraper import AutoScraper

UrlToScrape = "https://sandbox.oxylabs.io/products/3"
WantedList = ["Super Mario Galaxy 2", "91,99 €"]
 
InfoScraper = AutoScraper()
InfoScraper.build(UrlToScrape, wanted_list=WantedList)
```

The script above feeds a URL of a product page and a sample of required information from that page to the AutoScraper model. The ```build()``` method learns the rules for scraping information and preparing our ```InfoScraper``` for future use.

Now, let’s apply this ```InfoScraper``` tactic to a different product’s URL and see if it returns the desired information.

```
another_product_url = "https://sandbox.oxylabs.io/products/39"

data = InfoScraper.get_result_similar(another_product_url)
print(data)
```

Output:

```['Super Mario 64', '91,99 €']```

The script above applies ```InfoScraper``` to ```another_product_url``` and prints the ```data```. Depending on the target website you want to scrape, you may want to use the ```get_result_exact()``` function instead of ```get_result_similar()```. This should ensure that AutoScraper returns an accurate product title and price as defined by the ```WantedList```.

Additionally, it’s very important to provide a ```UrlToScrape``` that doesn’t have duplicate data that may match some unwanted elements. Consider this example:

```
from autoscraper import AutoScraper

UrlToScrape = "https://sandbox.oxylabs.io/products/1"
WantedList = ["The Legend of Zelda: Ocarina of Time", "91,99 €"]
 
InfoScraper = AutoScraper()
InfoScraper.build(UrlToScrape, wanted_list=WantedList)

another_product_url = "https://sandbox.oxylabs.io/products/39"

data = InfoScraper.get_result_exact(another_product_url)
print(data)
```

Here, the ```UrlToScrape``` has the price of ```91,99 €``` twice on the page, as highlighted in the screenshot:

![](screenshot_1.png) 

Hence, the code also matches the unwanted element with the price of ```91,99 €``` and additionally returns the price of a related product like this:

```['Super Mario 64', '87,99 €', '91,99 €']```

One way to solve this problem is to use the ```grouped=True``` parameter to return the data points with their corresponding AutoScraper rule names. Next, use the ```keep_rules()``` function and pass the rules you want to keep. In our code, we have to turn the data ```dictionary``` into a ```list``` to access and pass over the first and the last rule, containing accurate product title and price:

```
from autoscraper import AutoScraper

UrlToScrape = "https://sandbox.oxylabs.io/products/1"
WantedList = ["The Legend of Zelda: Ocarina of Time", "91,99 €"]
 
InfoScraper = AutoScraper()
InfoScraper.build(UrlToScrape, wanted_list=WantedList)

another_product_url = "https://sandbox.oxylabs.io/products/39"

data = InfoScraper.get_result_exact(another_product_url, grouped=True)
print(data)
print()

InfoScraper.keep_rules([list(data)[0], list(data)[-1]])
filtered_data = InfoScraper.get_result_exact(another_product_url)
print(filtered_data)
```

Please note that this method may return incorrect results if the actual price of the product isn’t the last item returned by the ```data``` object.

### Scraping all the products on a specific category

Install the [pandas](https://pypi.org/project/pandas/) and [openpyxl](https://pypi.org/project/openpyxl/) libraries via the terminal, which we’ll use to save the data to an Excel file:

```pip install pandas openpyxl```

Then, use the following Python script:

```
#ProductsByCategoryScraper.py
from autoscraper import AutoScraper
import pandas as pd
 
#ProductUrlScraper section
Playstation_5_Category = "https://sandbox.oxylabs.io/products/category/playstation-platform/playstation-5"
WantedList = ["https://sandbox.oxylabs.io/products/246"]
Product_Url_Scraper = AutoScraper()
Product_Url_Scraper.build(Playstation_5_Category, wanted_list=WantedList)
 
#ProductInfoScraper section
Product_Page_Url = "https://sandbox.oxylabs.io/products/246" 
WantedList = ["Ratchet & Clank: Rift Apart", "87,99 €"]
 
Product_Info_Scraper = AutoScraper()
Product_Info_Scraper.build(Product_Page_Url, wanted_list=WantedList)
 
#Scraping info of each product and storing into an Excel file
Products_Url_List = Product_Url_Scraper.get_result_similar(Playstation_5_Category) 
Products_Info_List = []
for Url in Products_Url_List:
  product_info = Product_Info_Scraper.get_result_exact(Url)
  Products_Info_List.append(product_info)
df = pd.DataFrame(Products_Info_List, columns =["Title", "Price"])
df.to_excel("products_playstation_5.xlsx", index=False)
```

The script above has three main constituents: two sections for building the scrapers and the third one to scrape data from all the products in the Playstation 5 category and save it as an Excel file. 

For this step, we’ve built ```Product_Url_Scraper``` to scrape all the similar product links on the [Playstation 5 Category](https://sandbox.oxylabs.io/products/category/playstation-platform/playstation-5?_gl=1*1frsqtt*_gcl_au*NzUxMjYzNDQ4LjE3MjY1NzMwNjc.) page. These thirteen links are stored in the ```Products_Url_List```. Now, for each URL in the ```Products_Url_List```, we apply the ```Product_Info_Scraper``` and append the scraped information to the ```Products_Info_List```. Finally, the ```Products_Info_List```  is converted to a data frame and then exported as an Excel file for future use.

Output:

![](screenshot_2.png) 

The output reflects achieving the initial goal – scraping titles and prices of all the products in the Playstation 5 category. 

Now, we know how to use a combination of multiple AutoScraper models to scrape data in bulk. You can re-formulate the script above to scrape all the products from all the categories and save them in different Excel files for each category. 

## How to use AutoScraper with proxies

The ```build```, ```get_result_similar```, and ```get_result_exact``` functions of AutoScraper accept request-related arguments in the request_args parameter. 

Here’s what testing and using AutoScraper with proxy IPs looks like:

```
from autoscraper import AutoScraper

UrlToScrape = "https://ip.oxylabs.io/"
WantedList = ["YOUR_REAL_IP_ADDRESS"]

proxy = {
    "http": "proxy_endpoint",
    "https": "proxy_endpoint",
}
 
InfoScraper = AutoScraper()
InfoScraper.build(UrlToScrape, wanted_list=WantedList)

data = InfoScraper.get_result_similar(UrlToScrape, request_args={"proxies": proxy})
print(data)
```

Visit https://ip.oxylabs.io/, copy the displayed IP address, and paste it instead of YOUR_REAL_IP_ADDRESS in the ```WantedList```. This information will be used to tell AutoScraper what kind of data to look for.

The proxy_endpoint refers to the address of a [proxy server](https://oxylabs.io/products/paid-proxy-servers?utm_source=github&utm_medium=referral&utm_content=automated-web-scraper-autoscraper&groupid=877) in the correct format (e.g., ```http://customer-USERNAME:PASSWORD@pr.oxylabs.io:7777```). The script above should work fine when proper proxy endpoints are added to the proxy dictionary. Every time you run the code, it outputs a proxy IP address that should be different from your actual IP. 

After you’ve successfully tested the proxy server connection, you can then use the [proxies](https://oxylabs.io/products/residential-proxy-pool?utm_source=github&utm_medium=referral&utm_content=automated-web-scraper-autoscraper&groupid=877) with the initial request like so:

```
from autoscraper import AutoScraper

UrlToScrape = "https://sandbox.oxylabs.io/products/3"
WantedList = ["Super Mario Galaxy 2", "91,99 €"]

proxy = {
    "http": "proxy_endpoint",
    "https": "proxy_endpoint",
}
 
InfoScraper = AutoScraper()
InfoScraper.build(UrlToScrape, wanted_list=WantedList, request_args={"proxies": proxy})
# Remaining code...
```

## Saving and loading an AutoScraper model

AutoScraper provides the ability to save and load a pre-trained scraper. We can use the following script to save the InfoScraper object to a file:

```InfoScraper.save("file_name")```

Similarly, we can load a scraper using:

```
SavedScraper = AutoScraper()
SavedScraper.load("file_name")
```

## Practical use cases

| Use case | What AutoScraper does |
| --- | --- |
| Prototyping a scraper quickly | Learns the fields from examples, with no selectors written |
| Product listings across a category | One model applied to every page of the same shape |
| Price monitoring | The saved model reloaded on a schedule |
| Similar pages on many sites | A separate model per layout, each trained from samples |
| Handing a scraper to someone else | The model file travels; the selector knowledge does not have to |
| Scaling past a handful of requests | The same model, routed through proxies as shown above |

## Why choose Oxylabs?

- **Access handled for you:** JavaScript rendering, proxy rotation and traffic challenges are the service's problem, not your code's.
- **Built for scale:** the same infrastructure behind millions of daily requests, with a 195+ country proxy pool underneath.
- **Output you can use:** Markdown, HTML, structured JSON or a screenshot, chosen per request.
- **Pay for results, not attempts:** you are charged for successfully delivered results — see [pricing](https://oxylabs.io/products/web-api/scrape/pricing?utm_source=github&utm_medium=referral&utm_content=automated-web-scraper-autoscraper&groupid=877).
- **Support around the clock:** 24/7 support, trusted by 15,000+ clients globally.

To evaluate our products before purchasing, you may request a free trial by submitting an inquiry. Free trials are subject to approval and involve no upfront commitment.

## FAQ

### How is AutoScraper different from BeautifulSoup?

BeautifulSoup parses markup you navigate yourself. AutoScraper infers the navigation from examples,
so you supply sample values rather than selectors.

### Does the model keep working when the site changes?

Only while the structure it learned stays recognisable. A redesign means retraining — the same
weakness any selector-based scraper has.

### Can I save a trained model?

Yes. Saving and loading a model is covered above, so training happens once and later runs just load
the file.

### Why do I need proxies with AutoScraper?

Because repeated requests from one address get rate-limited or blocked, whatever library made them.
The proxy section above shows how to route requests through one.

### Does it handle JavaScript-rendered pages?

Not on its own — it works on the HTML it receives. Pages that build their content in the browser
need something that renders them first.

## Learn more

- [Proxy integrations and code examples](https://oxylabs.io/resources/integrations?utm_source=github&utm_medium=referral&utm_content=automated-web-scraper-autoscraper&groupid=877)
- [Pricing](https://oxylabs.io/products/web-api/scrape/pricing?utm_source=github&utm_medium=referral&utm_content=automated-web-scraper-autoscraper&groupid=877)
- [Proxy documentation](https://developers.oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=automated-web-scraper-autoscraper&groupid=877)
- [Oxylabs Dashboard](https://dashboard.oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=automated-web-scraper-autoscraper&groupid=877)

## Contacts

If you have questions or need support, reach out at [support@oxylabs.io](mailto:support@oxylabs.io), through live chat on the [Oxylabs Dashboard](https://dashboard.oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=automated-web-scraper-autoscraper&groupid=877), or join our [Discord community](https://discord.gg/Pds3gBmKMH). You can also watch on [YouTube](https://www.youtube.com/@oxylabs) and follow Oxylabs on [GitHub](https://github.com/oxylabs). For enterprise inquiries, contact your dedicated account manager.
