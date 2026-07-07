[Autovit Cars Details Scraper](https://apify.com/ecomscrape/autovit-cars-details-scraper?fpr=data)

# Contact

If you encounter any issues or need to exchange information, please feel free to contact us through the following link:

[My profile](https://apify.com/ecomscrape)

# Autovit.ro Car Details Scraper: Extract Romanian Used Car Listings for Automotive Market Intelligence

## Introduction

Autovit.ro is Romania's premier online automotive marketplace, serving as the leading platform for buying and selling new and used vehicles. As part of the OLX Group automotive vertical, Autovit.ro hosts hundreds of thousands of vehicle listings with detailed specifications, pricing information, seller contacts, and comprehensive vehicle histories.

For automotive dealerships, market analysts, price comparison services, and automotive industry professionals operating in the Romanian market, accessing this structured vehicle data is essential. However, manually collecting detailed information from thousands of car listings is impractical and time-consuming, especially when conducting market analysis or competitive pricing research.

The Autovit.ro Car Details Scraper automates the extraction of detailed vehicle information from individual car listing pages. Whether you're analyzing used car market trends, monitoring competitor pricing, building automotive inventory databases, or conducting market research on vehicle availability and pricing in Romania, this scraper systematically collects data that would otherwise require extensive manual effort.

## Scraper Overview

The Autovit.ro Car Details Scraper is a specialized automotive data extraction tool designed to collect comprehensive vehicle information from individual car listing pages on Romania's largest automotive marketplace. This scraper uses advanced web automation to navigate car detail pages and extract complete vehicle specifications, pricing, seller information, and listing metadata.

Key advantages include residential proxy support for reliable Romanian data collection, configurable retry mechanisms for handling connection issues, and extraction of extensive vehicle details including technical specifications, equipment packages, verified car status, and seller contact information. It's particularly valuable for used car dealerships monitoring competitor inventory, automotive market researchers analyzing pricing trends, price comparison platforms, automotive data aggregators, and dealership networks tracking regional market dynamics.

The scraper handles various listing types including private sellers and dealership listings, extracting structured data that integrates seamlessly with automotive CRM systems, pricing analysis tools, and market intelligence platforms. It maintains accuracy while respecting platform policies and implementing ethical scraping practices.

## Input and Output Details

Example url 1: [https://www.autovit.ro/autoturisme/anunt/bmw-x4-ID7HKmgU.html?reason=ad_page&widget=recommendations](https://www.autovit.ro/autoturisme/anunt/bmw-x4-ID7HKmgU.html?reason=ad_page&widget=recommendations)

Example url 2: [https://www.autovit.ro/autoturisme/anunt/bmw-x1-ID7HKlYE.html?reason=ad_page&widget=recommendations](https://www.autovit.ro/autoturisme/anunt/bmw-x1-ID7HKlYE.html?reason=ad_page&widget=recommendations)

Example url 3: [https://www.autovit.ro/autoturisme/anunt/bmw-seria-3-ver-330e-iperformance-advantage-ID7HKRTA.html?reason=listing](https://www.autovit.ro/autoturisme/anunt/bmw-seria-3-ver-330e-iperformance-advantage-ID7HKRTA.html?reason=listing)

Example Screenshot of cars information page:

![](https://images.apifyusercontent.com/VVMqRs8SMDDKvGavWhO_wdg2329RnuHSYGp05HQzFFM/w:1800/cb:1/aHR0cHM6Ly9pLmliYi5jby9TV1EzeEJCL1NjcmVlbnNob3QtZnJvbS0yMDI2LTAxLTEyLTE2LTU1LTU2LnBuZw.webp)

### Input Format

The scraper accepts a JSON configuration focused on extracting detailed information from specific car listing pages.

```
{
  "proxy": {
    "useApifyProxy": true,
    "apifyProxyGroups": ["RESIDENTIAL"],
    "apifyProxyCountry": "RO"
  },
  "urls": [
    "https://www.autovit.ro/autoturisme/anunt/bmw-seria-3-ver-330e-iperformance-advantage-ID7HKRTA.html?reason=listing",
    "https://www.autovit.ro/autoturisme/anunt/bmw-x1-ID7HKlYE.html?reason=ad_page&widget=recommendations",
    "https://www.autovit.ro/autoturisme/anunt/bmw-x4-ID7HKmgU.html?reason=ad_page&widget=recommendations"
  ],
  "max_retries_per_url": 2
}
```

**The `urls` parameter**: Add the URLs of specific car detail pages you want to scrape from Autovit.ro. Paste URLs individually or use Bulk edit for prepared lists. These should be direct links to individual vehicle listings, not search result pages.

**The `max_retries_per_url` parameter**: Set the number of retry attempts for each URL if scraping is detected or pages fail to load. Default is 2, balancing thoroughness with efficiency.

**The `proxy` parameter**: Configure proxies for your scraper. For optimal results with Autovit.ro, use Romanian residential proxies (`apifyProxyCountry: "RO"`) to ensure reliable access and reduce detection risk.

### Output Format

**Example output**

```
[
  {
  "id": "7059482538",
  "status": "ACTIVE",
  "title": "BMW Seria 3 330e iPerformance Advantage",
  "url": "https://www.autovit.ro/autoturisme/anunt/bmw-seria-3-ver-330e-iperformance-advantage-ID7HKRTA.html",
  "images": {
    "photos": [
      {
        "id": "https://ireland.apollo.olxcdn.com/v1/files/eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJmbiI6ImhlaTdydHR6Mnpuby1BVVRPVklUUk8iLCJ3IjpbeyJmbiI6InE3bXo1M2JpZnB6ay1BVVRPVklUUk8iLCJzIjoiMTYiLCJhIjoiMCIsInAiOiIxMCwtMTAifV19.LXIe7uC4hme-LTDplRe4KALykxhbBVx0zRGUUKubFGs/image",
        "url": "https://ireland.apollo.olxcdn.com/v1/files/eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJmbiI6ImhlaTdydHR6Mnpuby1BVVRPVklUUk8iLCJ3IjpbeyJmbiI6InE3bXo1M2JpZnB6ay1BVVRPVklUUk8iLCJzIjoiMTYiLCJhIjoiMCIsInAiOiIxMCwtMTAifV19.LXIe7uC4hme-LTDplRe4KALykxhbBVx0zRGUUKubFGs/image"
      },
      {
        "id": "https://ireland.apollo.olxcdn.com/v1/files/eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJmbiI6InMzdXRpbzd3ZWZpNDMtQVVUT1ZJVFJPIiwidyI6W3siZm4iOiJxN216NTNiaWZwemstQVVUT1ZJVFJPIiwicyI6IjE2IiwiYSI6IjAiLCJwIjoiMTAsLTEwIn1dfQ.dan1HjyQw17NVBj8vyKRLqoj3GGHKp7NMLMXD2G_aQU/image",
        "url": "https://ireland.apollo.olxcdn.com/v1/files/eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJmbiI6InMzdXRpbzd3ZWZpNDMtQVVUT1ZJVFJPIiwidyI6W3siZm4iOiJxN216NTNiaWZwemstQVVUT1ZJVFJPIiwicyI6IjE2IiwiYSI6IjAiLCJwIjoiMTAsLTEwIn1dfQ.dan1HjyQw17NVBj8vyKRLqoj3GGHKp7NMLMXD2G_aQU/image"
      },
      {
        "id": "https://ireland.apollo.olxcdn.com/v1/files/eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJmbiI6Im10bG5teDlmMXk4NzMtQVVUT1ZJVFJPIiwidyI6W3siZm4iOiJxN216NTNiaWZwemstQVVUT1ZJVFJPIiwicyI6IjE2IiwiYSI6IjAiLCJwIjoiMTAsLTEwIn1dfQ.gC-O5YV9lnWkowcT50JC5rc06US8S7pm8CUzPACuSbE/image",
        "url": "https://ireland.apollo.olxcdn.com/v1/files/eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJmbiI6Im10bG5teDlmMXk4NzMtQVVUT1ZJVFJPIiwidyI6W3siZm4iOiJxN216NTNiaWZwemstQVVUT1ZJVFJPIiwicyI6IjE2IiwiYSI6IjAiLCJwIjoiMTAsLTEwIn1dfQ.gC-O5YV9lnWkowcT50JC5rc06US8S7pm8CUzPACuSbE/image"
      },
      {
        "id": "https://ireland.apollo.olxcdn.com/v1/files/eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJmbiI6IjA0d2hqNDF6bHp6cjItQVVUT1ZJVFJPIiwidyI6W3siZm4iOiJxN216NTNiaWZwemstQVVUT1ZJVFJPIiwicyI6IjE2IiwiYSI6IjAiLCJwIjoiMTAsLTEwIn1dfQ.njpBEbgSd-crON_6swQKjj3AcREz7AnmRO38rYqxwjk/image",
        "url": "https://ireland.apollo.olxcdn.com/v1/files/eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJmbiI6IjA0d2hqNDF6bHp6cjItQVVUT1ZJVFJPIiwidyI6W3siZm4iOiJxN216NTNiaWZwemstQVVUT1ZJVFJPIiwicyI6IjE2IiwiYSI6IjAiLCJwIjoiMTAsLTEwIn1dfQ.njpBEbgSd-crON_6swQKjj3AcREz7AnmRO38rYqxwjk/image"
      },
      {
        "id": "https://ireland.apollo.olxcdn.com/v1/files/eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJmbiI6Ijl2eGt0MzcwdWtpei1BVVRPVklUUk8iLCJ3IjpbeyJmbiI6InE3bXo1M2JpZnB6ay1BVVRPVklUUk8iLCJzIjoiMTYiLCJhIjoiMCIsInAiOiIxMCwtMTAifV19.HdWBItzLpLHMf_1IB0-gydWlwhJZ2WXd7ImeIpsjsIk/image",
        "url": "https://ireland.apollo.olxcdn.com/v1/files/eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJmbiI6Ijl2eGt0MzcwdWtpei1BVVRPVklUUk8iLCJ3IjpbeyJmbiI6InE3bXo1M2JpZnB6ay1BVVRPVklUUk8iLCJzIjoiMTYiLCJhIjoiMCIsInAiOiIxMCwtMTAifV19.HdWBItzLpLHMf_1IB0-gydWlwhJZ2WXd7ImeIpsjsIk/image"
      },
      {
        "id": "https://ireland.apollo.olxcdn.com/v1/files/eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJmbiI6IjhvajluZWZ6Y3ZkYi1BVVRPVklUUk8iLCJ3IjpbeyJmbiI6InE3bXo1M2JpZnB6ay1BVVRPVklUUk8iLCJzIjoiMTYiLCJhIjoiMCIsInAiOiIxMCwtMTAifV19.yMNUgA9DJgIQ9FQofCrrN9U_c8etYJghEBOti1wha4E/image",
        "url": "https://ireland.apollo.olxcdn.com/v1/files/eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJmbiI6IjhvajluZWZ6Y3ZkYi1BVVRPVklUUk8iLCJ3IjpbeyJmbiI6InE3bXo1M2JpZnB6ay1BVVRPVklUUk8iLCJzIjoiMTYiLCJhIjoiMCIsInAiOiIxMCwtMTAifV19.yMNUgA9DJgIQ9FQofCrrN9U_c8etYJghEBOti1wha4E/image"
      },
      {
        "id": "https://ireland.apollo.olxcdn.com/v1/files/eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJmbiI6InVleHZheW4zajVvZC1BVVRPVklUUk8iLCJ3IjpbeyJmbiI6InE3bXo1M2JpZnB6ay1BVVRPVklUUk8iLCJzIjoiMTYiLCJhIjoiMCIsInAiOiIxMCwtMTAifV19.eqmFQZ6SGpG8VOC6QZg8NDttpqGoOU1MK5RP5IgaGK4/image",
        "url": "https://ireland.apollo.olxcdn.com/v1/files/eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJmbiI6InVleHZheW4zajVvZC1BVVRPVklUUk8iLCJ3IjpbeyJmbiI6InE3bXo1M2JpZnB6ay1BVVRPVklUUk8iLCJzIjoiMTYiLCJhIjoiMCIsInAiOiIxMCwtMTAifV19.eqmFQZ6SGpG8VOC6QZg8NDttpqGoOU1MK5RP5IgaGK4/image"
      },
      {
        "id": "https://ireland.apollo.olxcdn.com/v1/files/eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJmbiI6ImhxejJpbDFhenVtZjItQVVUT1ZJVFJPIiwidyI6W3siZm4iOiJxN216NTNiaWZwemstQVVUT1ZJVFJPIiwicyI6IjE2IiwiYSI6IjAiLCJwIjoiMTAsLTEwIn1dfQ.U0ZLinX1i3NloODfVFfd1MqC0hdna4anB1hNzWjB-jg/image",
        "url": "https://ireland.apollo.olxcdn.com/v1/files/eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJmbiI6ImhxejJpbDFhenVtZjItQVVUT1ZJVFJPIiwidyI6W3siZm4iOiJxN216NTNiaWZwemstQVVUT1ZJVFJPIiwicyI6IjE2IiwiYSI6IjAiLCJwIjoiMTAsLTEwIn1dfQ.U0ZLinX1i3NloODfVFfd1MqC0hdna4anB1hNzWjB-jg/image"
      },
      {
        "id": "https://ireland.apollo.olxcdn.com/v1/files/eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJmbiI6Im5hdGd1N3FwM2YzMDEtQVVUT1ZJVFJPIiwidyI6W3siZm4iOiJxN216NTNiaWZwemstQVVUT1ZJVFJPIiwicyI6IjE2IiwiYSI6IjAiLCJwIjoiMTAsLTEwIn1dfQ.vS9uyytzXfGsXHjYI-fjBkmHHrciVtVVPy0GBSEWzSE/image",
        "url": "https://ireland.apollo.olxcdn.com/v1/files/eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJmbiI6Im5hdGd1N3FwM2YzMDEtQVVUT1ZJVFJPIiwidyI6W3siZm4iOiJxN216NTNiaWZwemstQVVUT1ZJVFJPIiwicyI6IjE2IiwiYSI6IjAiLCJwIjoiMTAsLTEwIn1dfQ.vS9uyytzXfGsXHjYI-fjBkmHHrciVtVVPy0GBSEWzSE/image"
      },
      {
        "id": "https://ireland.apollo.olxcdn.com/v1/files/eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJmbiI6ImExMnFmeHZmcHVxcTMtQVVUT1ZJVFJPIiwidyI6W3siZm4iOiJxN216NTNiaWZwemstQVVUT1ZJVFJPIiwicyI6IjE2IiwiYSI6IjAiLCJwIjoiMTAsLTEwIn1dfQ._JFnI_xMNxBZR1ujdaKttImolxSjtefXz9MVFlNRYAY/image",
        "url": "https://ireland.apollo.olxcdn.com/v1/files/eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJmbiI6ImExMnFmeHZmcHVxcTMtQVVUT1ZJVFJPIiwidyI6W3siZm4iOiJxN216NTNiaWZwemstQVVUT1ZJVFJPIiwicyI6IjE2IiwiYSI6IjAiLCJwIjoiMTAsLTEwIn1dfQ._JFnI_xMNxBZR1ujdaKttImolxSjtefXz9MVFlNRYAY/image"
      },
      {
        "id": "https://ireland.apollo.olxcdn.com/v1/files/eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJmbiI6InYyYzZnd2p1N3h6ZzMtQVVUT1ZJVFJPIiwidyI6W3siZm4iOiJxN216NTNiaWZwemstQVVUT1ZJVFJPIiwicyI6IjE2IiwiYSI6IjAiLCJwIjoiMTAsLTEwIn1dfQ.qa7xNevKkheTH_acbCWJ9TLm6u4ERMLy7xcjjN05VmE/image",
        "url": "https://ireland.apollo.olxcdn.com/v1/files/eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJmbiI6InYyYzZnd2p1N3h6ZzMtQVVUT1ZJVFJPIiwidyI6W3siZm4iOiJxN216NTNiaWZwemstQVVUT1ZJVFJPIiwicyI6IjE2IiwiYSI6IjAiLCJwIjoiMTAsLTEwIn1dfQ.qa7xNevKkheTH_acbCWJ9TLm6u4ERMLy7xcjjN05VmE/image"
      },
      {
        "id": "https://ireland.apollo.olxcdn.com/v1/files/eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJmbiI6Ind4dzNzd3gwOHhxdjEtQVVUT1ZJVFJPIiwidyI6W3siZm4iOiJxN216NTNiaWZwemstQVVUT1ZJVFJPIiwicyI6IjE2IiwiYSI6IjAiLCJwIjoiMTAsLTEwIn1dfQ.AN9XBi-wyY5l0jlu-nY7vwbB94soilAEiH8RBDHqXYk/image",
        "url": "https://ireland.apollo.olxcdn.com/v1/files/eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJmbiI6Ind4dzNzd3gwOHhxdjEtQVVUT1ZJVFJPIiwidyI6W3siZm4iOiJxN216NTNiaWZwemstQVVUT1ZJVFJPIiwicyI6IjE2IiwiYSI6IjAiLCJwIjoiMTAsLTEwIn1dfQ.AN9XBi-wyY5l0jlu-nY7vwbB94soilAEiH8RBDHqXYk/image"
      },
      {
        "id": "https://ireland.apollo.olxcdn.com/v1/files/eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJmbiI6Imc2emQ4YnUxOTYxMTMtQVVUT1ZJVFJPIiwidyI6W3siZm4iOiJxN216NTNiaWZwemstQVVUT1ZJVFJPIiwicyI6IjE2IiwiYSI6IjAiLCJwIjoiMTAsLTEwIn1dfQ.peucYkYKS6tZVLQWfQcrKoQ5MvltqoWLVBRJuOB42n4/image",
        "url": "https://ireland.apollo.olxcdn.com/v1/files/eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJmbiI6Imc2emQ4YnUxOTYxMTMtQVVUT1ZJVFJPIiwidyI6W3siZm4iOiJxN216NTNiaWZwemstQVVUT1ZJVFJPIiwicyI6IjE2IiwiYSI6IjAiLCJwIjoiMTAsLTEwIn1dfQ.peucYkYKS6tZVLQWfQcrKoQ5MvltqoWLVBRJuOB42n4/image"
      },
      {
        "id": "https://ireland.apollo.olxcdn.com/v1/files/eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJmbiI6InIwZWR1a3BnaTl0bzEtQVVUT1ZJVFJPIiwidyI6W3siZm4iOiJxN216NTNiaWZwemstQVVUT1ZJVFJPIiwicyI6IjE2IiwiYSI6IjAiLCJwIjoiMTAsLTEwIn1dfQ.q05hxZKzyMBbhHKhQfjIefgPcQtcJo37rPoGvGXk4HY/image",
        "url": "https://ireland.apollo.olxcdn.com/v1/files/eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJmbiI6InIwZWR1a3BnaTl0bzEtQVVUT1ZJVFJPIiwidyI6W3siZm4iOiJxN216NTNiaWZwemstQVVUT1ZJVFJPIiwicyI6IjE2IiwiYSI6IjAiLCJwIjoiMTAsLTEwIn1dfQ.q05hxZKzyMBbhHKhQfjIefgPcQtcJo37rPoGvGXk4HY/image"
      },
      {
        "id": "https://ireland.apollo.olxcdn.com/v1/files/eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJmbiI6InJzNGRzcHZ2M3FrYTItQVVUT1ZJVFJPIiwidyI6W3siZm4iOiJxN216NTNiaWZwemstQVVUT1ZJVFJPIiwicyI6IjE2IiwiYSI6IjAiLCJwIjoiMTAsLTEwIn1dfQ.wayDe-BQwysYf8Wt7HkMwYnOIwspsjQ51E3hqvxJiTo/image",
        "url": "https://ireland.apollo.olxcdn.com/v1/files/eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJmbiI6InJzNGRzcHZ2M3FrYTItQVVUT1ZJVFJPIiwidyI6W3siZm4iOiJxN216NTNiaWZwemstQVVUT1ZJVFJPIiwicyI6IjE2IiwiYSI6IjAiLCJwIjoiMTAsLTEwIn1dfQ.wayDe-BQwysYf8Wt7HkMwYnOIwspsjQ51E3hqvxJiTo/image"
      },
      {
        "id": "https://ireland.apollo.olxcdn.com/v1/files/eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJmbiI6IjFhN2s3MzBzeDB2YjMtQVVUT1ZJVFJPIiwidyI6W3siZm4iOiJxN216NTNiaWZwemstQVVUT1ZJVFJPIiwicyI6IjE2IiwiYSI6IjAiLCJwIjoiMTAsLTEwIn1dfQ.YJJHunW4zP25K8MjD9F7ej0-gnKOoiMzHq3pFNIlaow/image",
        "url": "https://ireland.apollo.olxcdn.com/v1/files/eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJmbiI6IjFhN2s3MzBzeDB2YjMtQVVUT1ZJVFJPIiwidyI6W3siZm4iOiJxN216NTNiaWZwemstQVVUT1ZJVFJPIiwicyI6IjE2IiwiYSI6IjAiLCJwIjoiMTAsLTEwIn1dfQ.YJJHunW4zP25K8MjD9F7ej0-gnKOoiMzHq3pFNIlaow/image"
      },
      {
        "id": "https://ireland.apollo.olxcdn.com/v1/files/eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJmbiI6IjlrcnQ2eDJteWRwdjEtQVVUT1ZJVFJPIiwidyI6W3siZm4iOiJxN216NTNiaWZwemstQVVUT1ZJVFJPIiwicyI6IjE2IiwiYSI6IjAiLCJwIjoiMTAsLTEwIn1dfQ.TWnDk8vnBrrsfBQ7YJhQLt104eXiye232aS-GBIT4cM/image",
        "url": "https://ireland.apollo.olxcdn.com/v1/files/eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJmbiI6IjlrcnQ2eDJteWRwdjEtQVVUT1ZJVFJPIiwidyI6W3siZm4iOiJxN216NTNiaWZwemstQVVUT1ZJVFJPIiwicyI6IjE2IiwiYSI6IjAiLCJwIjoiMTAsLTEwIn1dfQ.TWnDk8vnBrrsfBQ7YJhQLt104eXiye232aS-GBIT4cM/image"
      },
      {
        "id": "https://ireland.apollo.olxcdn.com/v1/files/eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJmbiI6IjlyeDF1emZxZW1rbS1BVVRPVklUUk8iLCJ3IjpbeyJmbiI6InE3bXo1M2JpZnB6ay1BVVRPVklUUk8iLCJzIjoiMTYiLCJhIjoiMCIsInAiOiIxMCwtMTAifV19.ygYhCJm5BNubNq_lmZa_1OPTSucorYJcInN2jNo3dQY/image",
        "url": "https://ireland.apollo.olxcdn.com/v1/files/eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJmbiI6IjlyeDF1emZxZW1rbS1BVVRPVklUUk8iLCJ3IjpbeyJmbiI6InE3bXo1M2JpZnB6ay1BVVRPVklUUk8iLCJzIjoiMTYiLCJhIjoiMCIsInAiOiIxMCwtMTAifV19.ygYhCJm5BNubNq_lmZa_1OPTSucorYJcInN2jNo3dQY/image"
      },
      {
        "id": "https://ireland.apollo.olxcdn.com/v1/files/eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJmbiI6IjZ2YzljYjFxcWV5cTItQVVUT1ZJVFJPIiwidyI6W3siZm4iOiJxN216NTNiaWZwemstQVVUT1ZJVFJPIiwicyI6IjE2IiwiYSI6IjAiLCJwIjoiMTAsLTEwIn1dfQ.BQWkRw1Ey16p4o38jc-wkGMb_1i17WyDSRpmrpdkPjI/image",
        "url": "https://ireland.apollo.olxcdn.com/v1/files/eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJmbiI6IjZ2YzljYjFxcWV5cTItQVVUT1ZJVFJPIiwidyI6W3siZm4iOiJxN216NTNiaWZwemstQVVUT1ZJVFJPIiwicyI6IjE2IiwiYSI6IjAiLCJwIjoiMTAsLTEwIn1dfQ.BQWkRw1Ey16p4o38jc-wkGMb_1i17WyDSRpmrpdkPjI/image"
      },
      {
        "id": "https://ireland.apollo.olxcdn.com/v1/files/eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJmbiI6Inh1cW5iM2tmdHN4MjItQVVUT1ZJVFJPIiwidyI6W3siZm4iOiJxN216NTNiaWZwemstQVVUT1ZJVFJPIiwicyI6IjE2IiwiYSI6IjAiLCJwIjoiMTAsLTEwIn1dfQ.xZT1_NXajZJ8pN8Ryf4PaphrgvjiunpgXOY2yIm4kns/image",
        "url": "https://ireland.apollo.olxcdn.com/v1/files/eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJmbiI6Inh1cW5iM2tmdHN4MjItQVVUT1ZJVFJPIiwidyI6W3siZm4iOiJxN216NTNiaWZwemstQVVUT1ZJVFJPIiwicyI6IjE2IiwiYSI6IjAiLCJwIjoiMTAsLTEwIn1dfQ.xZT1_NXajZJ8pN8Ryf4PaphrgvjiunpgXOY2yIm4kns/image"
      },
      {
        "id": "https://ireland.apollo.olxcdn.com/v1/files/eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJmbiI6IjcxeHMwdjZ1M2RucTItQVVUT1ZJVFJPIiwidyI6W3siZm4iOiJxN216NTNiaWZwemstQVVUT1ZJVFJPIiwicyI6IjE2IiwiYSI6IjAiLCJwIjoiMTAsLTEwIn1dfQ.GwB5aZO4IiLV6r4JneY8V3gbP18JsyAEm52PVJGK7dM/image",
        "url": "https://ireland.apollo.olxcdn.com/v1/files/eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJmbiI6IjcxeHMwdjZ1M2RucTItQVVUT1ZJVFJPIiwidyI6W3siZm4iOiJxN216NTNiaWZwemstQVVUT1ZJVFJPIiwicyI6IjE2IiwiYSI6IjAiLCJwIjoiMTAsLTEwIn1dfQ.GwB5aZO4IiLV6r4JneY8V3gbP18JsyAEm52PVJGK7dM/image"
      },
      {
        "id": "https://ireland.apollo.olxcdn.com/v1/files/eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJmbiI6ImJzMXQ4YXk5N3R1djItQVVUT1ZJVFJPIiwidyI6W3siZm4iOiJxN216NTNiaWZwemstQVVUT1ZJVFJPIiwicyI6IjE2IiwiYSI6IjAiLCJwIjoiMTAsLTEwIn1dfQ.aYaWb6tkS5KH6BJNCeNBQgtwzxsqPud9sIdh2GsWhFw/image",
        "url": "https://ireland.apollo.olxcdn.com/v1/files/eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJmbiI6ImJzMXQ4YXk5N3R1djItQVVUT1ZJVFJPIiwidyI6W3siZm4iOiJxN216NTNiaWZwemstQVVUT1ZJVFJPIiwicyI6IjE2IiwiYSI6IjAiLCJwIjoiMTAsLTEwIn1dfQ.aYaWb6tkS5KH6BJNCeNBQgtwzxsqPud9sIdh2GsWhFw/image"
      },
      {
        "id": "https://ireland.apollo.olxcdn.com/v1/files/eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJmbiI6Imd1ZXQ3NnoydzZpMzEtQVVUT1ZJVFJPIiwidyI6W3siZm4iOiJxN216NTNiaWZwemstQVVUT1ZJVFJPIiwicyI6IjE2IiwiYSI6IjAiLCJwIjoiMTAsLTEwIn1dfQ.oiVLBJkPzn93rBSFEVMVg1EGKW5fYHx_Nbwgo9CRCqU/image",
        "url": "https://ireland.apollo.olxcdn.com/v1/files/eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJmbiI6Imd1ZXQ3NnoydzZpMzEtQVVUT1ZJVFJPIiwidyI6W3siZm4iOiJxN216NTNiaWZwemstQVVUT1ZJVFJPIiwicyI6IjE2IiwiYSI6IjAiLCJwIjoiMTAsLTEwIn1dfQ.oiVLBJkPzn93rBSFEVMVg1EGKW5fYHx_Nbwgo9CRCqU/image"
      },
      {
        "id": "https://ireland.apollo.olxcdn.com/v1/files/eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJmbiI6Imh2Z2RzYmNnaWJjMjItQVVUT1ZJVFJPIiwidyI6W3siZm4iOiJxN216NTNiaWZwemstQVVUT1ZJVFJPIiwicyI6IjE2IiwiYSI6IjAiLCJwIjoiMTAsLTEwIn1dfQ.OMUKEVLmejkEgDKPAX59IEVcfQmBwGuip7NduGBhrio/image",
        "url": "https://ireland.apollo.olxcdn.com/v1/files/eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJmbiI6Imh2Z2RzYmNnaWJjMjItQVVUT1ZJVFJPIiwidyI6W3siZm4iOiJxN216NTNiaWZwemstQVVUT1ZJVFJPIiwicyI6IjE2IiwiYSI6IjAiLCJwIjoiMTAsLTEwIn1dfQ.OMUKEVLmejkEgDKPAX59IEVcfQmBwGuip7NduGBhrio/image"
      },
      {
        "id": "https://ireland.apollo.olxcdn.com/v1/files/eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJmbiI6Imc2cWc4MWlxZDNycC1BVVRPVklUUk8iLCJ3IjpbeyJmbiI6InE3bXo1M2JpZnB6ay1BVVRPVklUUk8iLCJzIjoiMTYiLCJhIjoiMCIsInAiOiIxMCwtMTAifV19.q4FXPw2RRETRWCdKigXpvEpDhaIDe9bU74RCw9q7S-c/image",
        "url": "https://ireland.apollo.olxcdn.com/v1/files/eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJmbiI6Imc2cWc4MWlxZDNycC1BVVRPVklUUk8iLCJ3IjpbeyJmbiI6InE3bXo1M2JpZnB6ay1BVVRPVklUUk8iLCJzIjoiMTYiLCJhIjoiMCIsInAiOiIxMCwtMTAifV19.q4FXPw2RRETRWCdKigXpvEpDhaIDe9bU74RCw9q7S-c/image"
      },
      {
        "id": "https://ireland.apollo.olxcdn.com/v1/files/eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJmbiI6ImRqd3IwZDF3azhvbS1BVVRPVklUUk8iLCJ3IjpbeyJmbiI6InE3bXo1M2JpZnB6ay1BVVRPVklUUk8iLCJzIjoiMTYiLCJhIjoiMCIsInAiOiIxMCwtMTAifV19.Ms6Jl08mOwFZnMJ0EIgniFcN7aDFbiDTE7sdAssExXw/image",
        "url": "https://ireland.apollo.olxcdn.com/v1/files/eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJmbiI6ImRqd3IwZDF3azhvbS1BVVRPVklUUk8iLCJ3IjpbeyJmbiI6InE3bXo1M2JpZnB6ay1BVVRPVklUUk8iLCJzIjoiMTYiLCJhIjoiMCIsInAiOiIxMCwtMTAifV19.Ms6Jl08mOwFZnMJ0EIgniFcN7aDFbiDTE7sdAssExXw/image"
      },
      {
        "id": "https://ireland.apollo.olxcdn.com/v1/files/eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJmbiI6ImRvN2J1dzJkcDgzdTItQVVUT1ZJVFJPIiwidyI6W3siZm4iOiJxN216NTNiaWZwemstQVVUT1ZJVFJPIiwicyI6IjE2IiwiYSI6IjAiLCJwIjoiMTAsLTEwIn1dfQ.RygCCrH47oGcH3LdJOwpu--q5Vc_Kv3YaZX3b-Dw5X4/image",
        "url": "https://ireland.apollo.olxcdn.com/v1/files/eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJmbiI6ImRvN2J1dzJkcDgzdTItQVVUT1ZJVFJPIiwidyI6W3siZm4iOiJxN216NTNiaWZwemstQVVUT1ZJVFJPIiwicyI6IjE2IiwiYSI6IjAiLCJwIjoiMTAsLTEwIn1dfQ.RygCCrH47oGcH3LdJOwpu--q5Vc_Kv3YaZX3b-Dw5X4/image"
      },
      {
        "id": "https://ireland.apollo.olxcdn.com/v1/files/eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJmbiI6IjlnYWVmOGR3MHJ4MDItQVVUT1ZJVFJPIiwidyI6W3siZm4iOiJxN216NTNiaWZwemstQVVUT1ZJVFJPIiwicyI6IjE2IiwiYSI6IjAiLCJwIjoiMTAsLTEwIn1dfQ.xyySxsj354zdxmBTVVOj_46tq7LdntdkVSRgcTQXgdQ/image",
        "url": "https://ireland.apollo.olxcdn.com/v1/files/eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJmbiI6IjlnYWVmOGR3MHJ4MDItQVVUT1ZJVFJPIiwidyI6W3siZm4iOiJxN216NTNiaWZwemstQVVUT1ZJVFJPIiwicyI6IjE2IiwiYSI6IjAiLCJwIjoiMTAsLTEwIn1dfQ.xyySxsj354zdxmBTVVOj_46tq7LdntdkVSRgcTQXgdQ/image"
      },
      {
        "id": "https://ireland.apollo.olxcdn.com/v1/files/eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJmbiI6IjF4bjM0eGRqb3B3ejEtQVVUT1ZJVFJPIiwidyI6W3siZm4iOiJxN216NTNiaWZwemstQVVUT1ZJVFJPIiwicyI6IjE2IiwiYSI6IjAiLCJwIjoiMTAsLTEwIn1dfQ.xf8Wk6MggejtHXkcFKyGfGRCTCoATHt3HHOvm2KYcMM/image",
        "url": "https://ireland.apollo.olxcdn.com/v1/files/eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJmbiI6IjF4bjM0eGRqb3B3ejEtQVVUT1ZJVFJPIiwidyI6W3siZm4iOiJxN216NTNiaWZwemstQVVUT1ZJVFJPIiwicyI6IjE2IiwiYSI6IjAiLCJwIjoiMTAsLTEwIn1dfQ.xf8Wk6MggejtHXkcFKyGfGRCTCoATHt3HHOvm2KYcMM/image"
      },
      {
        "id": "https://ireland.apollo.olxcdn.com/v1/files/eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJmbiI6ImwwZ3l5ODRtc2YxbTItQVVUT1ZJVFJPIiwidyI6W3siZm4iOiJxN216NTNiaWZwemstQVVUT1ZJVFJPIiwicyI6IjE2IiwiYSI6IjAiLCJwIjoiMTAsLTEwIn1dfQ.rNarnccosgq3eMvVIfkGvYetya9Xhiv8VqfKi2K3P8c/image",
        "url": "https://ireland.apollo.olxcdn.com/v1/files/eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJmbiI6ImwwZ3l5ODRtc2YxbTItQVVUT1ZJVFJPIiwidyI6W3siZm4iOiJxN216NTNiaWZwemstQVVUT1ZJVFJPIiwicyI6IjE2IiwiYSI6IjAiLCJwIjoiMTAsLTEwIn1dfQ.rNarnccosgq3eMvVIfkGvYetya9Xhiv8VqfKi2K3P8c/image"
      },
      {
        "id": "https://ireland.apollo.olxcdn.com/v1/files/eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJmbiI6ImlxbnkyNXdxMGpuczItQVVUT1ZJVFJPIiwidyI6W3siZm4iOiJxN216NTNiaWZwemstQVVUT1ZJVFJPIiwicyI6IjE2IiwiYSI6IjAiLCJwIjoiMTAsLTEwIn1dfQ.hIDKLNrr9k_yuJkChuXqrQ8BrdfWGbOT_VKHDAxUYY8/image",
        "url": "https://ireland.apollo.olxcdn.com/v1/files/eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJmbiI6ImlxbnkyNXdxMGpuczItQVVUT1ZJVFJPIiwidyI6W3siZm4iOiJxN216NTNiaWZwemstQVVUT1ZJVFJPIiwicyI6IjE2IiwiYSI6IjAiLCJwIjoiMTAsLTEwIn1dfQ.hIDKLNrr9k_yuJkChuXqrQ8BrdfWGbOT_VKHDAxUYY8/image"
      },
      {
        "id": "https://ireland.apollo.olxcdn.com/v1/files/eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJmbiI6IjR6MmE1c3U4NWpqbC1BVVRPVklUUk8iLCJ3IjpbeyJmbiI6InE3bXo1M2JpZnB6ay1BVVRPVklUUk8iLCJzIjoiMTYiLCJhIjoiMCIsInAiOiIxMCwtMTAifV19.XDABOBhdgFOk66qwc2tl-SxgDd_QkYtjInNpVF1N1BA/image",
        "url": "https://ireland.apollo.olxcdn.com/v1/files/eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJmbiI6IjR6MmE1c3U4NWpqbC1BVVRPVklUUk8iLCJ3IjpbeyJmbiI6InE3bXo1M2JpZnB6ay1BVVRPVklUUk8iLCJzIjoiMTYiLCJhIjoiMCIsInAiOiIxMCwtMTAifV19.XDABOBhdgFOk66qwc2tl-SxgDd_QkYtjInNpVF1N1BA/image"
      },
      {
        "id": "https://ireland.apollo.olxcdn.com/v1/files/eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJmbiI6IndmNXljbW5tNTlwbDEtQVVUT1ZJVFJPIiwidyI6W3siZm4iOiJxN216NTNiaWZwemstQVVUT1ZJVFJPIiwicyI6IjE2IiwiYSI6IjAiLCJwIjoiMTAsLTEwIn1dfQ.e7Ty6odaOqWhx8Lz4YLzVyiIX0W1Qac0ofebBxRuxTg/image",
        "url": "https://ireland.apollo.olxcdn.com/v1/files/eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJmbiI6IndmNXljbW5tNTlwbDEtQVVUT1ZJVFJPIiwidyI6W3siZm4iOiJxN216NTNiaWZwemstQVVUT1ZJVFJPIiwicyI6IjE2IiwiYSI6IjAiLCJwIjoiMTAsLTEwIn1dfQ.e7Ty6odaOqWhx8Lz4YLzVyiIX0W1Qac0ofebBxRuxTg/image"
      },
      {
        "id": "https://ireland.apollo.olxcdn.com/v1/files/eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJmbiI6InJwY3BxYTYyYnYyZTMtQVVUT1ZJVFJPIiwidyI6W3siZm4iOiJxN216NTNiaWZwemstQVVUT1ZJVFJPIiwicyI6IjE2IiwiYSI6IjAiLCJwIjoiMTAsLTEwIn1dfQ.ysBeoxAR7aF7Dx382vgxRav4PM9w5Uamoq6JKDJfwY8/image",
        "url": "https://ireland.apollo.olxcdn.com/v1/files/eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJmbiI6InJwY3BxYTYyYnYyZTMtQVVUT1ZJVFJPIiwidyI6W3siZm4iOiJxN216NTNiaWZwemstQVVUT1ZJVFJPIiwicyI6IjE2IiwiYSI6IjAiLCJwIjoiMTAsLTEwIn1dfQ.ysBeoxAR7aF7Dx382vgxRav4PM9w5Uamoq6JKDJfwY8/image"
      },
      {
        "id": "https://ireland.apollo.olxcdn.com/v1/files/eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJmbiI6Ind4MzEzajB6dmtmZy1BVVRPVklUUk8iLCJ3IjpbeyJmbiI6InE3bXo1M2JpZnB6ay1BVVRPVklUUk8iLCJzIjoiMTYiLCJhIjoiMCIsInAiOiIxMCwtMTAifV19.2Myes5PMsxuP41sCyZ3GpXRIJaR65e2nVwoFgPBcku8/image",
        "url": "https://ireland.apollo.olxcdn.com/v1/files/eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJmbiI6Ind4MzEzajB6dmtmZy1BVVRPVklUUk8iLCJ3IjpbeyJmbiI6InE3bXo1M2JpZnB6ay1BVVRPVklUUk8iLCJzIjoiMTYiLCJhIjoiMCIsInAiOiIxMCwtMTAifV19.2Myes5PMsxuP41sCyZ3GpXRIJaR65e2nVwoFgPBcku8/image"
      },
      {
        "id": "https://ireland.apollo.olxcdn.com/v1/files/eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJmbiI6InRnYnJjMnR1NXplcjEtQVVUT1ZJVFJPIiwidyI6W3siZm4iOiJxN216NTNiaWZwemstQVVUT1ZJVFJPIiwicyI6IjE2IiwiYSI6IjAiLCJwIjoiMTAsLTEwIn1dfQ.b2-KFTqujtyGVHU-HdyBxB1bJX3-0VDWi22OrW5qIqs/image",
        "url": "https://ireland.apollo.olxcdn.com/v1/files/eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJmbiI6InRnYnJjMnR1NXplcjEtQVVUT1ZJVFJPIiwidyI6W3siZm4iOiJxN216NTNiaWZwemstQVVUT1ZJVFJPIiwicyI6IjE2IiwiYSI6IjAiLCJwIjoiMTAsLTEwIn1dfQ.b2-KFTqujtyGVHU-HdyBxB1bJX3-0VDWi22OrW5qIqs/image"
      },
      {
        "id": "https://ireland.apollo.olxcdn.com/v1/files/eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJmbiI6IjlhaWtoYnIxenkxZDItQVVUT1ZJVFJPIiwidyI6W3siZm4iOiJxN216NTNiaWZwemstQVVUT1ZJVFJPIiwicyI6IjE2IiwiYSI6IjAiLCJwIjoiMTAsLTEwIn1dfQ.GGqcfIkcCZb0CCgALz73qBU_CSo1-vtjd7MCplKSNgM/image",
        "url": "https://ireland.apollo.olxcdn.com/v1/files/eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJmbiI6IjlhaWtoYnIxenkxZDItQVVUT1ZJVFJPIiwidyI6W3siZm4iOiJxN216NTNiaWZwemstQVVUT1ZJVFJPIiwicyI6IjE2IiwiYSI6IjAiLCJwIjoiMTAsLTEwIn1dfQ.GGqcfIkcCZb0CCgALz73qBU_CSo1-vtjd7MCplKSNgM/image"
      },
      {
        "id": "https://ireland.apollo.olxcdn.com/v1/files/eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJmbiI6Imx5M3R3YmYyOTdwYzEtQVVUT1ZJVFJPIiwidyI6W3siZm4iOiJxN216NTNiaWZwemstQVVUT1ZJVFJPIiwicyI6IjE2IiwiYSI6IjAiLCJwIjoiMTAsLTEwIn1dfQ.UO0jzwLiHLycAyDJ8s7v8rINZKG4eJQNgoQSLgzQYgc/image",
        "url": "https://ireland.apollo.olxcdn.com/v1/files/eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJmbiI6Imx5M3R3YmYyOTdwYzEtQVVUT1ZJVFJPIiwidyI6W3siZm4iOiJxN216NTNiaWZwemstQVVUT1ZJVFJPIiwicyI6IjE2IiwiYSI6IjAiLCJwIjoiMTAsLTEwIn1dfQ.UO0jzwLiHLycAyDJ8s7v8rINZKG4eJQNgoQSLgzQYgc/image"
      }
    ],
    "thumbnails": [
      {
        "id": "https://ireland.apollo.olxcdn.com/v1/files/eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJmbiI6ImhlaTdydHR6Mnpuby1BVVRPVklUUk8iLCJ3IjpbeyJmbiI6InE3bXo1M2JpZnB6ay1BVVRPVklUUk8iLCJzIjoiMTYiLCJhIjoiMCIsInAiOiIxMCwtMTAifV19.LXIe7uC4hme-LTDplRe4KALykxhbBVx0zRGUUKubFGs/image",
        "url": "https://ireland.apollo.olxcdn.com/v1/files/eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJmbiI6ImhlaTdydHR6Mnpuby1BVVRPVklUUk8iLCJ3IjpbeyJmbiI6InE3bXo1M2JpZnB6ay1BVVRPVklUUk8iLCJzIjoiMTYiLCJhIjoiMCIsInAiOiIxMCwtMTAifV19.LXIe7uC4hme-LTDplRe4KALykxhbBVx0zRGUUKubFGs/image;s=148x110"
      },
      {
        "id": "https://ireland.apollo.olxcdn.com/v1/files/eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJmbiI6InMzdXRpbzd3ZWZpNDMtQVVUT1ZJVFJPIiwidyI6W3siZm4iOiJxN216NTNiaWZwemstQVVUT1ZJVFJPIiwicyI6IjE2IiwiYSI6IjAiLCJwIjoiMTAsLTEwIn1dfQ.dan1HjyQw17NVBj8vyKRLqoj3GGHKp7NMLMXD2G_aQU/image",
        "url": "https://ireland.apollo.olxcdn.com/v1/files/eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJmbiI6InMzdXRpbzd3ZWZpNDMtQVVUT1ZJVFJPIiwidyI6W3siZm4iOiJxN216NTNiaWZwemstQVVUT1ZJVFJPIiwicyI6IjE2IiwiYSI6IjAiLCJwIjoiMTAsLTEwIn1dfQ.dan1HjyQw17NVBj8vyKRLqoj3GGHKp7NMLMXD2G_aQU/image;s=148x110"
      },
      {
        "id": "https://ireland.apollo.olxcdn.com/v1/files/eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJmbiI6Im10bG5teDlmMXk4NzMtQVVUT1ZJVFJPIiwidyI6W3siZm4iOiJxN216NTNiaWZwemstQVVUT1ZJVFJPIiwicyI6IjE2IiwiYSI6IjAiLCJwIjoiMTAsLTEwIn1dfQ.gC-O5YV9lnWkowcT50JC5rc06US8S7pm8CUzPACuSbE/image",
        "url": "https://ireland.apollo.olxcdn.com/v1/files/eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJmbiI6Im10bG5teDlmMXk4NzMtQVVUT1ZJVFJPIiwidyI6W3siZm4iOiJxN216NTNiaWZwemstQVVUT1ZJVFJPIiwicyI6IjE2IiwiYSI6IjAiLCJwIjoiMTAsLTEwIn1dfQ.gC-O5YV9lnWkowcT50JC5rc06US8S7pm8CUzPACuSbE/image;s=148x110"
      },
      {
        "id": "https://ireland.apollo.olxcdn.com/v1/files/eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJmbiI6IjA0d2hqNDF6bHp6cjItQVVUT1ZJVFJPIiwidyI6W3siZm4iOiJxN216NTNiaWZwemstQVVUT1ZJVFJPIiwicyI6IjE2IiwiYSI6IjAiLCJwIjoiMTAsLTEwIn1dfQ.njpBEbgSd-crON_6swQKjj3AcREz7AnmRO38rYqxwjk/image",
        "url": "https://ireland.apollo.olxcdn.com/v1/files/eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJmbiI6IjA0d2hqNDF6bHp6cjItQVVUT1ZJVFJPIiwidyI6W3siZm4iOiJxN216NTNiaWZwemstQVVUT1ZJVFJPIiwicyI6IjE2IiwiYSI6IjAiLCJwIjoiMTAsLTEwIn1dfQ.njpBEbgSd-crON_6swQKjj3AcREz7AnmRO38rYqxwjk/image;s=148x110"
      },
      {
        "id": "https://ireland.apollo.olxcdn.com/v1/files/eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJmbiI6Ijl2eGt0MzcwdWtpei1BVVRPVklUUk8iLCJ3IjpbeyJmbiI6InE3bXo1M2JpZnB6ay1BVVRPVklUUk8iLCJzIjoiMTYiLCJhIjoiMCIsInAiOiIxMCwtMTAifV19.HdWBItzLpLHMf_1IB0-gydWlwhJZ2WXd7ImeIpsjsIk/image",
        "url": "https://ireland.apollo.olxcdn.com/v1/files/eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJmbiI6Ijl2eGt0MzcwdWtpei1BVVRPVklUUk8iLCJ3IjpbeyJmbiI6InE3bXo1M2JpZnB6ay1BVVRPVklUUk8iLCJzIjoiMTYiLCJhIjoiMCIsInAiOiIxMCwtMTAifV19.HdWBItzLpLHMf_1IB0-gydWlwhJZ2WXd7ImeIpsjsIk/image;s=148x110"
      },
      {
        "id": "https://ireland.apollo.olxcdn.com/v1/files/eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJmbiI6IjhvajluZWZ6Y3ZkYi1BVVRPVklUUk8iLCJ3IjpbeyJmbiI6InE3bXo1M2JpZnB6ay1BVVRPVklUUk8iLCJzIjoiMTYiLCJhIjoiMCIsInAiOiIxMCwtMTAifV19.yMNUgA9DJgIQ9FQofCrrN9U_c8etYJghEBOti1wha4E/image",
        "url": "https://ireland.apollo.olxcdn.com/v1/files/eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJmbiI6IjhvajluZWZ6Y3ZkYi1BVVRPVklUUk8iLCJ3IjpbeyJmbiI6InE3bXo1M2JpZnB6ay1BVVRPVklUUk8iLCJzIjoiMTYiLCJhIjoiMCIsInAiOiIxMCwtMTAifV19.yMNUgA9DJgIQ9FQofCrrN9U_c8etYJghEBOti1wha4E/image;s=148x110"
      },
      {
        "id": "https://ireland.apollo.olxcdn.com/v1/files/eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJmbiI6InVleHZheW4zajVvZC1BVVRPVklUUk8iLCJ3IjpbeyJmbiI6InE3bXo1M2JpZnB6ay1BVVRPVklUUk8iLCJzIjoiMTYiLCJhIjoiMCIsInAiOiIxMCwtMTAifV19.eqmFQZ6SGpG8VOC6QZg8NDttpqGoOU1MK5RP5IgaGK4/image",
        "url": "https://ireland.apollo.olxcdn.com/v1/files/eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJmbiI6InVleHZheW4zajVvZC1BVVRPVklUUk8iLCJ3IjpbeyJmbiI6InE3bXo1M2JpZnB6ay1BVVRPVklUUk8iLCJzIjoiMTYiLCJhIjoiMCIsInAiOiIxMCwtMTAifV19.eqmFQZ6SGpG8VOC6QZg8NDttpqGoOU1MK5RP5IgaGK4/image;s=148x110"
      },
      {
        "id": "https://ireland.apollo.olxcdn.com/v1/files/eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJmbiI6ImhxejJpbDFhenVtZjItQVVUT1ZJVFJPIiwidyI6W3siZm4iOiJxN216NTNiaWZwemstQVVUT1ZJVFJPIiwicyI6IjE2IiwiYSI6IjAiLCJwIjoiMTAsLTEwIn1dfQ.U0ZLinX1i3NloODfVFfd1MqC0hdna4anB1hNzWjB-jg/image",
        "url": "https://ireland.apollo.olxcdn.com/v1/files/eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJmbiI6ImhxejJpbDFhenVtZjItQVVUT1ZJVFJPIiwidyI6W3siZm4iOiJxN216NTNiaWZwemstQVVUT1ZJVFJPIiwicyI6IjE2IiwiYSI6IjAiLCJwIjoiMTAsLTEwIn1dfQ.U0ZLinX1i3NloODfVFfd1MqC0hdna4anB1hNzWjB-jg/image;s=148x110"
      },
      {
        "id": "https://ireland.apollo.olxcdn.com/v1/files/eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJmbiI6Im5hdGd1N3FwM2YzMDEtQVVUT1ZJVFJPIiwidyI6W3siZm4iOiJxN216NTNiaWZwemstQVVUT1ZJVFJPIiwicyI6IjE2IiwiYSI6IjAiLCJwIjoiMTAsLTEwIn1dfQ.vS9uyytzXfGsXHjYI-fjBkmHHrciVtVVPy0GBSEWzSE/image",
        "url": "https://ireland.apollo.olxcdn.com/v1/files/eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJmbiI6Im5hdGd1N3FwM2YzMDEtQVVUT1ZJVFJPIiwidyI6W3siZm4iOiJxN216NTNiaWZwemstQVVUT1ZJVFJPIiwicyI6IjE2IiwiYSI6IjAiLCJwIjoiMTAsLTEwIn1dfQ.vS9uyytzXfGsXHjYI-fjBkmHHrciVtVVPy0GBSEWzSE/image;s=148x110"
      },
      {
        "id": "https://ireland.apollo.olxcdn.com/v1/files/eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJmbiI6ImExMnFmeHZmcHVxcTMtQVVUT1ZJVFJPIiwidyI6W3siZm4iOiJxN216NTNiaWZwemstQVVUT1ZJVFJPIiwicyI6IjE2IiwiYSI6IjAiLCJwIjoiMTAsLTEwIn1dfQ._JFnI_xMNxBZR1ujdaKttImolxSjtefXz9MVFlNRYAY/image",
        "url": "https://ireland.apollo.olxcdn.com/v1/files/eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJmbiI6ImExMnFmeHZmcHVxcTMtQVVUT1ZJVFJPIiwidyI6W3siZm4iOiJxN216NTNiaWZwemstQVVUT1ZJVFJPIiwicyI6IjE2IiwiYSI6IjAiLCJwIjoiMTAsLTEwIn1dfQ._JFnI_xMNxBZR1ujdaKttImolxSjtefXz9MVFlNRYAY/image;s=148x110"
      },
      {
        "id": "https://ireland.apollo.olxcdn.com/v1/files/eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJmbiI6InYyYzZnd2p1N3h6ZzMtQVVUT1ZJVFJPIiwidyI6W3siZm4iOiJxN216NTNiaWZwemstQVVUT1ZJVFJPIiwicyI6IjE2IiwiYSI6IjAiLCJwIjoiMTAsLTEwIn1dfQ.qa7xNevKkheTH_acbCWJ9TLm6u4ERMLy7xcjjN05VmE/image",
        "url": "https://ireland.apollo.olxcdn.com/v1/files/eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJmbiI6InYyYzZnd2p1N3h6ZzMtQVVUT1ZJVFJPIiwidyI6W3siZm4iOiJxN216NTNiaWZwemstQVVUT1ZJVFJPIiwicyI6IjE2IiwiYSI6IjAiLCJwIjoiMTAsLTEwIn1dfQ.qa7xNevKkheTH_acbCWJ9TLm6u4ERMLy7xcjjN05VmE/image;s=148x110"
      },
      {
        "id": "https://ireland.apollo.olxcdn.com/v1/files/eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJmbiI6Ind4dzNzd3gwOHhxdjEtQVVUT1ZJVFJPIiwidyI6W3siZm4iOiJxN216NTNiaWZwemstQVVUT1ZJVFJPIiwicyI6IjE2IiwiYSI6IjAiLCJwIjoiMTAsLTEwIn1dfQ.AN9XBi-wyY5l0jlu-nY7vwbB94soilAEiH8RBDHqXYk/image",
        "url": "https://ireland.apollo.olxcdn.com/v1/files/eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJmbiI6Ind4dzNzd3gwOHhxdjEtQVVUT1ZJVFJPIiwidyI6W3siZm4iOiJxN216NTNiaWZwemstQVVUT1ZJVFJPIiwicyI6IjE2IiwiYSI6IjAiLCJwIjoiMTAsLTEwIn1dfQ.AN9XBi-wyY5l0jlu-nY7vwbB94soilAEiH8RBDHqXYk/image;s=148x110"
      },
      {
        "id": "https://ireland.apollo.olxcdn.com/v1/files/eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJmbiI6Imc2emQ4YnUxOTYxMTMtQVVUT1ZJVFJPIiwidyI6W3siZm4iOiJxN216NTNiaWZwemstQVVUT1ZJVFJPIiwicyI6IjE2IiwiYSI6IjAiLCJwIjoiMTAsLTEwIn1dfQ.peucYkYKS6tZVLQWfQcrKoQ5MvltqoWLVBRJuOB42n4/image",
        "url": "https://ireland.apollo.olxcdn.com/v1/files/eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJmbiI6Imc2emQ4YnUxOTYxMTMtQVVUT1ZJVFJPIiwidyI6W3siZm4iOiJxN216NTNiaWZwemstQVVUT1ZJVFJPIiwicyI6IjE2IiwiYSI6IjAiLCJwIjoiMTAsLTEwIn1dfQ.peucYkYKS6tZVLQWfQcrKoQ5MvltqoWLVBRJuOB42n4/image;s=148x110"
      },
      {
        "id": "https://ireland.apollo.olxcdn.com/v1/files/eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJmbiI6InIwZWR1a3BnaTl0bzEtQVVUT1ZJVFJPIiwidyI6W3siZm4iOiJxN216NTNiaWZwemstQVVUT1ZJVFJPIiwicyI6IjE2IiwiYSI6IjAiLCJwIjoiMTAsLTEwIn1dfQ.q05hxZKzyMBbhHKhQfjIefgPcQtcJo37rPoGvGXk4HY/image",
        "url": "https://ireland.apollo.olxcdn.com/v1/files/eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJmbiI6InIwZWR1a3BnaTl0bzEtQVVUT1ZJVFJPIiwidyI6W3siZm4iOiJxN216NTNiaWZwemstQVVUT1ZJVFJPIiwicyI6IjE2IiwiYSI6IjAiLCJwIjoiMTAsLTEwIn1dfQ.q05hxZKzyMBbhHKhQfjIefgPcQtcJo37rPoGvGXk4HY/image;s=148x110"
      },
      {
        "id": "https://ireland.apollo.olxcdn.com/v1/files/eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJmbiI6InJzNGRzcHZ2M3FrYTItQVVUT1ZJVFJPIiwidyI6W3siZm4iOiJxN216NTNiaWZwemstQVVUT1ZJVFJPIiwicyI6IjE2IiwiYSI6IjAiLCJwIjoiMTAsLTEwIn1dfQ.wayDe-BQwysYf8Wt7HkMwYnOIwspsjQ51E3hqvxJiTo/image",
        "url": "https://ireland.apollo.olxcdn.com/v1/files/eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJmbiI6InJzNGRzcHZ2M3FrYTItQVVUT1ZJVFJPIiwidyI6W3siZm4iOiJxN216NTNiaWZwemstQVVUT1ZJVFJPIiwicyI6IjE2IiwiYSI6IjAiLCJwIjoiMTAsLTEwIn1dfQ.wayDe-BQwysYf8Wt7HkMwYnOIwspsjQ51E3hqvxJiTo/image;s=148x110"
      },
      {
        "id": "https://ireland.apollo.olxcdn.com/v1/files/eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJmbiI6IjFhN2s3MzBzeDB2YjMtQVVUT1ZJVFJPIiwidyI6W3siZm4iOiJxN216NTNiaWZwemstQVVUT1ZJVFJPIiwicyI6IjE2IiwiYSI6IjAiLCJwIjoiMTAsLTEwIn1dfQ.YJJHunW4zP25K8MjD9F7ej0-gnKOoiMzHq3pFNIlaow/image",
        "url": "https://ireland.apollo.olxcdn.com/v1/files/eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJmbiI6IjFhN2s3MzBzeDB2YjMtQVVUT1ZJVFJPIiwidyI6W3siZm4iOiJxN216NTNiaWZwemstQVVUT1ZJVFJPIiwicyI6IjE2IiwiYSI6IjAiLCJwIjoiMTAsLTEwIn1dfQ.YJJHunW4zP25K8MjD9F7ej0-gnKOoiMzHq3pFNIlaow/image;s=148x110"
      },
      {
        "id": "https://ireland.apollo.olxcdn.com/v1/files/eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJmbiI6IjlrcnQ2eDJteWRwdjEtQVVUT1ZJVFJPIiwidyI6W3siZm4iOiJxN216NTNiaWZwemstQVVUT1ZJVFJPIiwicyI6IjE2IiwiYSI6IjAiLCJwIjoiMTAsLTEwIn1dfQ.TWnDk8vnBrrsfBQ7YJhQLt104eXiye232aS-GBIT4cM/image",
        "url": "https://ireland.apollo.olxcdn.com/v1/files/eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJmbiI6IjlrcnQ2eDJteWRwdjEtQVVUT1ZJVFJPIiwidyI6W3siZm4iOiJxN216NTNiaWZwemstQVVUT1ZJVFJPIiwicyI6IjE2IiwiYSI6IjAiLCJwIjoiMTAsLTEwIn1dfQ.TWnDk8vnBrrsfBQ7YJhQLt104eXiye232aS-GBIT4cM/image;s=148x110"
      },
      {
        "id": "https://ireland.apollo.olxcdn.com/v1/files/eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJmbiI6IjlyeDF1emZxZW1rbS1BVVRPVklUUk8iLCJ3IjpbeyJmbiI6InE3bXo1M2JpZnB6ay1BVVRPVklUUk8iLCJzIjoiMTYiLCJhIjoiMCIsInAiOiIxMCwtMTAifV19.ygYhCJm5BNubNq_lmZa_1OPTSucorYJcInN2jNo3dQY/image",
        "url": "https://ireland.apollo.olxcdn.com/v1/files/eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJmbiI6IjlyeDF1emZxZW1rbS1BVVRPVklUUk8iLCJ3IjpbeyJmbiI6InE3bXo1M2JpZnB6ay1BVVRPVklUUk8iLCJzIjoiMTYiLCJhIjoiMCIsInAiOiIxMCwtMTAifV19.ygYhCJm5BNubNq_lmZa_1OPTSucorYJcInN2jNo3dQY/image;s=148x110"
      },
      {
        "id": "https://ireland.apollo.olxcdn.com/v1/files/eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJmbiI6IjZ2YzljYjFxcWV5cTItQVVUT1ZJVFJPIiwidyI6W3siZm4iOiJxN216NTNiaWZwemstQVVUT1ZJVFJPIiwicyI6IjE2IiwiYSI6IjAiLCJwIjoiMTAsLTEwIn1dfQ.BQWkRw1Ey16p4o38jc-wkGMb_1i17WyDSRpmrpdkPjI/image",
        "url": "https://ireland.apollo.olxcdn.com/v1/files/eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJmbiI6IjZ2YzljYjFxcWV5cTItQVVUT1ZJVFJPIiwidyI6W3siZm4iOiJxN216NTNiaWZwemstQVVUT1ZJVFJPIiwicyI6IjE2IiwiYSI6IjAiLCJwIjoiMTAsLTEwIn1dfQ.BQWkRw1Ey16p4o38jc-wkGMb_1i17WyDSRpmrpdkPjI/image;s=148x110"
      },
      {
        "id": "https://ireland.apollo.olxcdn.com/v1/files/eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJmbiI6Inh1cW5iM2tmdHN4MjItQVVUT1ZJVFJPIiwidyI6W3siZm4iOiJxN216NTNiaWZwemstQVVUT1ZJVFJPIiwicyI6IjE2IiwiYSI6IjAiLCJwIjoiMTAsLTEwIn1dfQ.xZT1_NXajZJ8pN8Ryf4PaphrgvjiunpgXOY2yIm4kns/image",
        "url": "https://ireland.apollo.olxcdn.com/v1/files/eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJmbiI6Inh1cW5iM2tmdHN4MjItQVVUT1ZJVFJPIiwidyI6W3siZm4iOiJxN216NTNiaWZwemstQVVUT1ZJVFJPIiwicyI6IjE2IiwiYSI6IjAiLCJwIjoiMTAsLTEwIn1dfQ.xZT1_NXajZJ8pN8Ryf4PaphrgvjiunpgXOY2yIm4kns/image;s=148x110"
      },
      {
        "id": "https://ireland.apollo.olxcdn.com/v1/files/eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJmbiI6IjcxeHMwdjZ1M2RucTItQVVUT1ZJVFJPIiwidyI6W3siZm4iOiJxN216NTNiaWZwemstQVVUT1ZJVFJPIiwicyI6IjE2IiwiYSI6IjAiLCJwIjoiMTAsLTEwIn1dfQ.GwB5aZO4IiLV6r4JneY8V3gbP18JsyAEm52PVJGK7dM/image",
        "url": "https://ireland.apollo.olxcdn.com/v1/files/eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJmbiI6IjcxeHMwdjZ1M2RucTItQVVUT1ZJVFJPIiwidyI6W3siZm4iOiJxN216NTNiaWZwemstQVVUT1ZJVFJPIiwicyI6IjE2IiwiYSI6IjAiLCJwIjoiMTAsLTEwIn1dfQ.GwB5aZO4IiLV6r4JneY8V3gbP18JsyAEm52PVJGK7dM/image;s=148x110"
      },
      {
        "id": "https://ireland.apollo.olxcdn.com/v1/files/eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJmbiI6ImJzMXQ4YXk5N3R1djItQVVUT1ZJVFJPIiwidyI6W3siZm4iOiJxN216NTNiaWZwemstQVVUT1ZJVFJPIiwicyI6IjE2IiwiYSI6IjAiLCJwIjoiMTAsLTEwIn1dfQ.aYaWb6tkS5KH6BJNCeNBQgtwzxsqPud9sIdh2GsWhFw/image",
        "url": "https://ireland.apollo.olxcdn.com/v1/files/eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJmbiI6ImJzMXQ4YXk5N3R1djItQVVUT1ZJVFJPIiwidyI6W3siZm4iOiJxN216NTNiaWZwemstQVVUT1ZJVFJPIiwicyI6IjE2IiwiYSI6IjAiLCJwIjoiMTAsLTEwIn1dfQ.aYaWb6tkS5KH6BJNCeNBQgtwzxsqPud9sIdh2GsWhFw/image;s=148x110"
      },
      {
        "id": "https://ireland.apollo.olxcdn.com/v1/files/eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJmbiI6Imd1ZXQ3NnoydzZpMzEtQVVUT1ZJVFJPIiwidyI6W3siZm4iOiJxN216NTNiaWZwemstQVVUT1ZJVFJPIiwicyI6IjE2IiwiYSI6IjAiLCJwIjoiMTAsLTEwIn1dfQ.oiVLBJkPzn93rBSFEVMVg1EGKW5fYHx_Nbwgo9CRCqU/image",
        "url": "https://ireland.apollo.olxcdn.com/v1/files/eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJmbiI6Imd1ZXQ3NnoydzZpMzEtQVVUT1ZJVFJPIiwidyI6W3siZm4iOiJxN216NTNiaWZwemstQVVUT1ZJVFJPIiwicyI6IjE2IiwiYSI6IjAiLCJwIjoiMTAsLTEwIn1dfQ.oiVLBJkPzn93rBSFEVMVg1EGKW5fYHx_Nbwgo9CRCqU/image;s=148x110"
      },
      {
        "id": "https://ireland.apollo.olxcdn.com/v1/files/eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJmbiI6Imh2Z2RzYmNnaWJjMjItQVVUT1ZJVFJPIiwidyI6W3siZm4iOiJxN216NTNiaWZwemstQVVUT1ZJVFJPIiwicyI6IjE2IiwiYSI6IjAiLCJwIjoiMTAsLTEwIn1dfQ.OMUKEVLmejkEgDKPAX59IEVcfQmBwGuip7NduGBhrio/image",
        "url": "https://ireland.apollo.olxcdn.com/v1/files/eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJmbiI6Imh2Z2RzYmNnaWJjMjItQVVUT1ZJVFJPIiwidyI6W3siZm4iOiJxN216NTNiaWZwemstQVVUT1ZJVFJPIiwicyI6IjE2IiwiYSI6IjAiLCJwIjoiMTAsLTEwIn1dfQ.OMUKEVLmejkEgDKPAX59IEVcfQmBwGuip7NduGBhrio/image;s=148x110"
      },
      {
        "id": "https://ireland.apollo.olxcdn.com/v1/files/eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJmbiI6Imc2cWc4MWlxZDNycC1BVVRPVklUUk8iLCJ3IjpbeyJmbiI6InE3bXo1M2JpZnB6ay1BVVRPVklUUk8iLCJzIjoiMTYiLCJhIjoiMCIsInAiOiIxMCwtMTAifV19.q4FXPw2RRETRWCdKigXpvEpDhaIDe9bU74RCw9q7S-c/image",
        "url": "https://ireland.apollo.olxcdn.com/v1/files/eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJmbiI6Imc2cWc4MWlxZDNycC1BVVRPVklUUk8iLCJ3IjpbeyJmbiI6InE3bXo1M2JpZnB6ay1BVVRPVklUUk8iLCJzIjoiMTYiLCJhIjoiMCIsInAiOiIxMCwtMTAifV19.q4FXPw2RRETRWCdKigXpvEpDhaIDe9bU74RCw9q7S-c/image;s=148x110"
      },
      {
        "id": "https://ireland.apollo.olxcdn.com/v1/files/eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJmbiI6ImRqd3IwZDF3azhvbS1BVVRPVklUUk8iLCJ3IjpbeyJmbiI6InE3bXo1M2JpZnB6ay1BVVRPVklUUk8iLCJzIjoiMTYiLCJhIjoiMCIsInAiOiIxMCwtMTAifV19.Ms6Jl08mOwFZnMJ0EIgniFcN7aDFbiDTE7sdAssExXw/image",
        "url": "https://ireland.apollo.olxcdn.com/v1/files/eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJmbiI6ImRqd3IwZDF3azhvbS1BVVRPVklUUk8iLCJ3IjpbeyJmbiI6InE3bXo1M2JpZnB6ay1BVVRPVklUUk8iLCJzIjoiMTYiLCJhIjoiMCIsInAiOiIxMCwtMTAifV19.Ms6Jl08mOwFZnMJ0EIgniFcN7aDFbiDTE7sdAssExXw/image;s=148x110"
      },
      {
        "id": "https://ireland.apollo.olxcdn.com/v1/files/eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJmbiI6ImRvN2J1dzJkcDgzdTItQVVUT1ZJVFJPIiwidyI6W3siZm4iOiJxN216NTNiaWZwemstQVVUT1ZJVFJPIiwicyI6IjE2IiwiYSI6IjAiLCJwIjoiMTAsLTEwIn1dfQ.RygCCrH47oGcH3LdJOwpu--q5Vc_Kv3YaZX3b-Dw5X4/image",
        "url": "https://ireland.apollo.olxcdn.com/v1/files/eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJmbiI6ImRvN2J1dzJkcDgzdTItQVVUT1ZJVFJPIiwidyI6W3siZm4iOiJxN216NTNiaWZwemstQVVUT1ZJVFJPIiwicyI6IjE2IiwiYSI6IjAiLCJwIjoiMTAsLTEwIn1dfQ.RygCCrH47oGcH3LdJOwpu--q5Vc_Kv3YaZX3b-Dw5X4/image;s=148x110"
      },
      {
        "id": "https://ireland.apollo.olxcdn.com/v1/files/eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJmbiI6IjlnYWVmOGR3MHJ4MDItQVVUT1ZJVFJPIiwidyI6W3siZm4iOiJxN216NTNiaWZwemstQVVUT1ZJVFJPIiwicyI6IjE2IiwiYSI6IjAiLCJwIjoiMTAsLTEwIn1dfQ.xyySxsj354zdxmBTVVOj_46tq7LdntdkVSRgcTQXgdQ/image",
        "url": "https://ireland.apollo.olxcdn.com/v1/files/eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJmbiI6IjlnYWVmOGR3MHJ4MDItQVVUT1ZJVFJPIiwidyI6W3siZm4iOiJxN216NTNiaWZwemstQVVUT1ZJVFJPIiwicyI6IjE2IiwiYSI6IjAiLCJwIjoiMTAsLTEwIn1dfQ.xyySxsj354zdxmBTVVOj_46tq7LdntdkVSRgcTQXgdQ/image;s=148x110"
      },
      {
        "id": "https://ireland.apollo.olxcdn.com/v1/files/eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJmbiI6IjF4bjM0eGRqb3B3ejEtQVVUT1ZJVFJPIiwidyI6W3siZm4iOiJxN216NTNiaWZwemstQVVUT1ZJVFJPIiwicyI6IjE2IiwiYSI6IjAiLCJwIjoiMTAsLTEwIn1dfQ.xf8Wk6MggejtHXkcFKyGfGRCTCoATHt3HHOvm2KYcMM/image",
        "url": "https://ireland.apollo.olxcdn.com/v1/files/eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJmbiI6IjF4bjM0eGRqb3B3ejEtQVVUT1ZJVFJPIiwidyI6W3siZm4iOiJxN216NTNiaWZwemstQVVUT1ZJVFJPIiwicyI6IjE2IiwiYSI6IjAiLCJwIjoiMTAsLTEwIn1dfQ.xf8Wk6MggejtHXkcFKyGfGRCTCoATHt3HHOvm2KYcMM/image;s=148x110"
      },
      {
        "id": "https://ireland.apollo.olxcdn.com/v1/files/eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJmbiI6ImwwZ3l5ODRtc2YxbTItQVVUT1ZJVFJPIiwidyI6W3siZm4iOiJxN216NTNiaWZwemstQVVUT1ZJVFJPIiwicyI6IjE2IiwiYSI6IjAiLCJwIjoiMTAsLTEwIn1dfQ.rNarnccosgq3eMvVIfkGvYetya9Xhiv8VqfKi2K3P8c/image",
        "url": "https://ireland.apollo.olxcdn.com/v1/files/eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJmbiI6ImwwZ3l5ODRtc2YxbTItQVVUT1ZJVFJPIiwidyI6W3siZm4iOiJxN216NTNiaWZwemstQVVUT1ZJVFJPIiwicyI6IjE2IiwiYSI6IjAiLCJwIjoiMTAsLTEwIn1dfQ.rNarnccosgq3eMvVIfkGvYetya9Xhiv8VqfKi2K3P8c/image;s=148x110"
      },
      {
        "id": "https://ireland.apollo.olxcdn.com/v1/files/eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJmbiI6ImlxbnkyNXdxMGpuczItQVVUT1ZJVFJPIiwidyI6W3siZm4iOiJxN216NTNiaWZwemstQVVUT1ZJVFJPIiwicyI6IjE2IiwiYSI6IjAiLCJwIjoiMTAsLTEwIn1dfQ.hIDKLNrr9k_yuJkChuXqrQ8BrdfWGbOT_VKHDAxUYY8/image",
        "url": "https://ireland.apollo.olxcdn.com/v1/files/eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJmbiI6ImlxbnkyNXdxMGpuczItQVVUT1ZJVFJPIiwidyI6W3siZm4iOiJxN216NTNiaWZwemstQVVUT1ZJVFJPIiwicyI6IjE2IiwiYSI6IjAiLCJwIjoiMTAsLTEwIn1dfQ.hIDKLNrr9k_yuJkChuXqrQ8BrdfWGbOT_VKHDAxUYY8/image;s=148x110"
      },
      {
        "id": "https://ireland.apollo.olxcdn.com/v1/files/eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJmbiI6IjR6MmE1c3U4NWpqbC1BVVRPVklUUk8iLCJ3IjpbeyJmbiI6InE3bXo1M2JpZnB6ay1BVVRPVklUUk8iLCJzIjoiMTYiLCJhIjoiMCIsInAiOiIxMCwtMTAifV19.XDABOBhdgFOk66qwc2tl-SxgDd_QkYtjInNpVF1N1BA/image",
        "url": "https://ireland.apollo.olxcdn.com/v1/files/eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJmbiI6IjR6MmE1c3U4NWpqbC1BVVRPVklUUk8iLCJ3IjpbeyJmbiI6InE3bXo1M2JpZnB6ay1BVVRPVklUUk8iLCJzIjoiMTYiLCJhIjoiMCIsInAiOiIxMCwtMTAifV19.XDABOBhdgFOk66qwc2tl-SxgDd_QkYtjInNpVF1N1BA/image;s=148x110"
      },
      {
        "id": "https://ireland.apollo.olxcdn.com/v1/files/eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJmbiI6IndmNXljbW5tNTlwbDEtQVVUT1ZJVFJPIiwidyI6W3siZm4iOiJxN216NTNiaWZwemstQVVUT1ZJVFJPIiwicyI6IjE2IiwiYSI6IjAiLCJwIjoiMTAsLTEwIn1dfQ.e7Ty6odaOqWhx8Lz4YLzVyiIX0W1Qac0ofebBxRuxTg/image",
        "url": "https://ireland.apollo.olxcdn.com/v1/files/eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJmbiI6IndmNXljbW5tNTlwbDEtQVVUT1ZJVFJPIiwidyI6W3siZm4iOiJxN216NTNiaWZwemstQVVUT1ZJVFJPIiwicyI6IjE2IiwiYSI6IjAiLCJwIjoiMTAsLTEwIn1dfQ.e7Ty6odaOqWhx8Lz4YLzVyiIX0W1Qac0ofebBxRuxTg/image;s=148x110"
      },
      {
        "id": "https://ireland.apollo.olxcdn.com/v1/files/eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJmbiI6InJwY3BxYTYyYnYyZTMtQVVUT1ZJVFJPIiwidyI6W3siZm4iOiJxN216NTNiaWZwemstQVVUT1ZJVFJPIiwicyI6IjE2IiwiYSI6IjAiLCJwIjoiMTAsLTEwIn1dfQ.ysBeoxAR7aF7Dx382vgxRav4PM9w5Uamoq6JKDJfwY8/image",
        "url": "https://ireland.apollo.olxcdn.com/v1/files/eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJmbiI6InJwY3BxYTYyYnYyZTMtQVVUT1ZJVFJPIiwidyI6W3siZm4iOiJxN216NTNiaWZwemstQVVUT1ZJVFJPIiwicyI6IjE2IiwiYSI6IjAiLCJwIjoiMTAsLTEwIn1dfQ.ysBeoxAR7aF7Dx382vgxRav4PM9w5Uamoq6JKDJfwY8/image;s=148x110"
      },
      {
        "id": "https://ireland.apollo.olxcdn.com/v1/files/eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJmbiI6Ind4MzEzajB6dmtmZy1BVVRPVklUUk8iLCJ3IjpbeyJmbiI6InE3bXo1M2JpZnB6ay1BVVRPVklUUk8iLCJzIjoiMTYiLCJhIjoiMCIsInAiOiIxMCwtMTAifV19.2Myes5PMsxuP41sCyZ3GpXRIJaR65e2nVwoFgPBcku8/image",
        "url": "https://ireland.apollo.olxcdn.com/v1/files/eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJmbiI6Ind4MzEzajB6dmtmZy1BVVRPVklUUk8iLCJ3IjpbeyJmbiI6InE3bXo1M2JpZnB6ay1BVVRPVklUUk8iLCJzIjoiMTYiLCJhIjoiMCIsInAiOiIxMCwtMTAifV19.2Myes5PMsxuP41sCyZ3GpXRIJaR65e2nVwoFgPBcku8/image;s=148x110"
      },
      {
        "id": "https://ireland.apollo.olxcdn.com/v1/files/eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJmbiI6InRnYnJjMnR1NXplcjEtQVVUT1ZJVFJPIiwidyI6W3siZm4iOiJxN216NTNiaWZwemstQVVUT1ZJVFJPIiwicyI6IjE2IiwiYSI6IjAiLCJwIjoiMTAsLTEwIn1dfQ.b2-KFTqujtyGVHU-HdyBxB1bJX3-0VDWi22OrW5qIqs/image",
        "url": "https://ireland.apollo.olxcdn.com/v1/files/eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJmbiI6InRnYnJjMnR1NXplcjEtQVVUT1ZJVFJPIiwidyI6W3siZm4iOiJxN216NTNiaWZwemstQVVUT1ZJVFJPIiwicyI6IjE2IiwiYSI6IjAiLCJwIjoiMTAsLTEwIn1dfQ.b2-KFTqujtyGVHU-HdyBxB1bJX3-0VDWi22OrW5qIqs/image;s=148x110"
      },
      {
        "id": "https://ireland.apollo.olxcdn.com/v1/files/eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJmbiI6IjlhaWtoYnIxenkxZDItQVVUT1ZJVFJPIiwidyI6W3siZm4iOiJxN216NTNiaWZwemstQVVUT1ZJVFJPIiwicyI6IjE2IiwiYSI6IjAiLCJwIjoiMTAsLTEwIn1dfQ.GGqcfIkcCZb0CCgALz73qBU_CSo1-vtjd7MCplKSNgM/image",
        "url": "https://ireland.apollo.olxcdn.com/v1/files/eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJmbiI6IjlhaWtoYnIxenkxZDItQVVUT1ZJVFJPIiwidyI6W3siZm4iOiJxN216NTNiaWZwemstQVVUT1ZJVFJPIiwicyI6IjE2IiwiYSI6IjAiLCJwIjoiMTAsLTEwIn1dfQ.GGqcfIkcCZb0CCgALz73qBU_CSo1-vtjd7MCplKSNgM/image;s=148x110"
      },
      {
        "id": "https://ireland.apollo.olxcdn.com/v1/files/eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJmbiI6Imx5M3R3YmYyOTdwYzEtQVVUT1ZJVFJPIiwidyI6W3siZm4iOiJxN216NTNiaWZwemstQVVUT1ZJVFJPIiwicyI6IjE2IiwiYSI6IjAiLCJwIjoiMTAsLTEwIn1dfQ.UO0jzwLiHLycAyDJ8s7v8rINZKG4eJQNgoQSLgzQYgc/image",
        "url": "https://ireland.apollo.olxcdn.com/v1/files/eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJmbiI6Imx5M3R3YmYyOTdwYzEtQVVUT1ZJVFJPIiwidyI6W3siZm4iOiJxN216NTNiaWZwemstQVVUT1ZJVFJPIiwicyI6IjE2IiwiYSI6IjAiLCJwIjoiMTAsLTEwIn1dfQ.UO0jzwLiHLycAyDJ8s7v8rINZKG4eJQNgoQSLgzQYgc/image;s=148x110"
      }
    ]
  },
  "price": {
    "value": "12999",
    "currency": "EUR",
    "labels": [
      "ad-page-negotiable-tag"
    ],
    "is_under_budget": false
  },
  "main_features": [
    "2018",
    "168 000 km",
    "1 998 cm3",
    "Hibrid Plug-In"
  ],
  "phone_numbers": [
    "CHxGatCz+8VgepBoi5CB52uIo17Iv4RsReOJCA==.1.vzVejkyd6WytjD+ysl3ovQ=="
  ],
  "badges": [],
  "description": "<p>Bmw 330e I Performance Hybrid Facelift Euro 6b</p><p><br></p><p>-Cutie Automata tip Tronic</p><p>-3 Moduri de Condus Sport Confort ECO</p><p>-Faruri ful LED Angeleyes</p><p>-Interior piele SPORT</p><p>-Sistem de Navigatie toata Europa</p><p>-Pilot Automat</p><p>-Limitator de Viteza</p><p>-Asistenta la Franare</p><p>- Dublu Climatronic</p><p>-Senzor Parcare Fata Spate cu Afisaj</p><p>-Radio CD DVD AUX USB Bluetootch</p><p>-Car Kit prin Bluetootch</p><p>-Servo Tronic</p><p>-Abs DTC Air Bag</p><p>-Auto HOLD</p><p>-Pachet M Interior Exterior</p><p>-Evacuare Sport</p><p>-Jante Aluminiu pe 17</p><p>-Lumina Ambientala Interior Exterior</p><p>-Volan piele Sport</p><p>-Pachet Crom Exterior</p><p>-Senzor de Lumina</p><p>-Senzor de Ploaie</p><p>-Comenzi pe Volan</p><p>-Computer de Bord</p><p>-Proiectoare Ceata</p><p><br></p><p>-Capacitate 1998CM Benzina+electric</p><p>-Putere a Sistemului e de 252 Cp</p><p>-Putere motor Electric 88CP</p><p>-Putere motor 184 CP</p><p>-Autonomie Electrica 40km</p><p><br></p><p>-Recent Adusa in Tara</p><p>-Stare Impecabila</p>",
  "seller": {
    "type": "PROFESSIONAL",
    "name": "DLN AUTO",
    "features_badges": [
      {
        "code": "dealer",
        "label": "Dealer"
      },
      {
        "code": "registration-date",
        "label": "Vânzător pe Autovit.ro din 2025"
      }
    ],
    "logos": [
      {
        "id": "eyJmbiI6ImllY291aGFzMmR3LUFVVE9WSVRSTyJ9.Qkrmshfo4yQ1ROA4Sok5pbQGN8h28kr1hpILtdpmay4",
        "href": "https://dlnauto.autovit.ro",
        "image": {
          "alt": "DLN AUTO",
          "src": "https://ireland.apollo.olxcdn.com/v1/files/eyJmbiI6ImllY291aGFzMmR3LUFVVE9WSVRSTyJ9.Qkrmshfo4yQ1ROA4Sok5pbQGN8h28kr1hpILtdpmay4/image"
        },
        "type": "logo"
      }
    ],
    "seller_url": "https://dlnauto.autovit.ro/inventory",
    "website": "",
    "benefits": [
      "PREMIUM_BADGE",
      "ADS_DURATION",
      "AUTOMATIC_AD_BUMPS",
      "MORE_PHONES",
      "OLX_EXPORT",
      "LINK_TO_DEALER_PAGE_IN_RESULTS",
      "API_ACCESS",
      "RELIABILITY_BADGE_TOOLTIP",
      "DEALER_LOGO_IN_AD_PAGE",
      "DEALER_LOGO_IN_RESULTS",
      "EXTERNAL_LINK",
      "SIMILAR_ADS",
      "MAP",
      "CALLTRACKING_CALL_LOGS",
      "CALLTRACKING_RANKING",
      "CALLTRACKING_WEEKLY_REPORT",
      "CALLTRACKING",
      "ADVERT_RANKING",
      "ADVERT_RANKING_PRICE_SORT",
      "PRICE_RECOMMENDATION",
      "PHOTO_GALLERY",
      "RESPOND_QUICKLY_BADGE",
      "EXPORT_STATS_CSV",
      "OLX_VAS",
      "VAS_NOTIFICATION",
      "VAS_SCHEDULE",
      "VAS_RECOMMENDATION",
      "AD_QUALITY_INSIGHTS",
      "DEALER_PAGE",
      "DEALER_IDENTITY_ELEMENTS",
      "BUYER_PROFILE",
      "BUSINESS_SITE_PRO",
      "MARKET_DATA",
      "TOP_ADS",
      "APPRAISAL_TOOL",
      "SALESPERSON_PROFILE",
      "MULTI_USER",
      "ACCESS_CONTROL",
      "AUTOVIT_CLUB",
      "MAX_PICTURES",
      "LINK_TO_DEALER_PAGE_IN_AD_PAGE",
      "BUYER_PROFILE",
      "CLUB_AUTOVIT",
      "SIMILAR_ADS",
      "MARKET_DATA",
      "APPRAISAL_TOOL",
      "BUSINESS_SITE_PRO",
      "SALESPERSON_PROFILE"
    ],
    "dealer_package": {
      "__typename": "SellerPackage",
      "id": "44",
      "name": "Platinum Plus",
      "badge_url": null
    },
    "number_of_active_ads": 19,
    "location": {
      "address": "Calea Baciului 2, Cluj-Napoca, România",
      "city": "Cluj-Napoca",
      "city_id": 52953,
      "region": "",
      "country": "Romania",
      "postal_code": "407055",
      "short_address": "Calea Baciului 2, Cluj-Napoca, România - 407055 Cluj-Napoca, Judet Cluj (Romania)",
      "canonicals": {
        "city": "cluj-napoca",
        "region": "cluj-judet",
        "subregion": "cluj-napoca"
      },
      "map": {
        "latitude": 46.785675,
        "longitude": 23.5489472,
        "zoom": 12,
        "radius": 0
      }
    },
    "working_hours": null,
    "services": [],
    "id": "4494755",
    "uuid": "5bedb288-9633-4604-9fe5-eeb214593043"
  },
  "equipment": [
    {
      "key": "audio_and_computing",
      "label": "Audio si tehnologie",
      "values": [
        {
          "key": "bluetooth_interface",
          "label": "Bluetooth"
        },
        {
          "key": "radio",
          "label": "Radio"
        },
        {
          "key": "hands_free_system",
          "label": "Sistem hands-free"
        },
        {
          "key": "usb_in",
          "label": "Port USB"
        },
        {
          "key": "navigation_system",
          "label": "Sistem navigatie"
        },
        {
          "key": "soundsystem",
          "label": "Sistem audio"
        },
        {
          "key": "voice_control_for_vehicle_functions",
          "label": "Control vocal"
        }
      ]
    },
    {
      "key": "comfort_and_addons",
      "label": "Confort si echipamente optionale",
      "values": [
        {
          "key": "air_conditioning_type",
          "label": "Climatronic 2 zone"
        },
        {
          "key": "upholstery_type",
          "label": "Tapiterie piele"
        },
        {
          "key": "sport_seats_front",
          "label": "Scaune sport fata"
        },
        {
          "key": "armrest_front",
          "label": "Cotiera (fata)"
        },
        {
          "key": "armrest_rear",
          "label": "Cotiera (spate)"
        },
        {
          "key": "leather_steering_wheel",
          "label": "Volan piele"
        },
        {
          "key": "sports_steering_wheel",
          "label": "Volan sport"
        },
        {
          "key": "steering_wheel_with_radio_operation",
          "label": "Volan cu comenzi"
        },
        {
          "key": "multi_functional_steering_wheel",
          "label": "Volan multifunctional"
        },
        {
          "key": "leather_gearshifterswitch",
          "label": "Schimbator viteze piele"
        },
        {
          "key": "keyless_entry",
          "label": "Keyless entry"
        },
        {
          "key": "keyless_go",
          "label": "Keyless go"
        },
        {
          "key": "keyless_engine_start",
          "label": "Pornire motor Keyless"
        },
        {
          "key": "rain_sensor",
          "label": "Senzor ploaie"
        },
        {
          "key": "power_windows_front",
          "label": "Geamuri electrice fata"
        },
        {
          "key": "power_windows_rear",
          "label": "Geamuri electrice spate"
        }
      ]
    },
    {
      "key": "electronics_and_driver_assistance",
      "label": "Electronice si sisteme de asistenta",
      "values": [
        {
          "key": "cruisecontrol_type",
          "label": "Pilot automat"
        },
        {
          "key": "headlight_lamp_type",
          "label": "Faruri LED"
        },
        {
          "key": "park_distance_control_rear",
          "label": "Senzori parcare spate"
        },
        {
          "key": "door_mirror_electrically_adjustable_in_general",
          "label": "Oglinzi exterioare cu reglare electrica"
        },
        {
          "key": "door_mirrors_heated",
          "label": "Oglinzi exterioare incalzite"
        },
        {
          "key": "door_mirrors_electrically_foldable",
          "label": "Oglinzi exterioare rabatabile electric"
        },
        {
          "key": "speed_limiter",
          "label": "Limitator viteza"
        },
        {
          "key": "traction_control",
          "label": "Controlul tractiunii"
        },
        {
          "key": "hill_descent_control",
          "label": "Asistenta in panta"
        },
        {
          "key": "hill_holder",
          "label": "Asistenta in rampa"
        },
        {
          "key": "adaptive_light",
          "label": "Faruri autoadaptive"
        },
        {
          "key": "dynamic_directional_lights",
          "label": "Faruri directionale dinamice"
        },
        {
          "key": "headlamp_wash",
          "label": "Spalare faruri"
        },
        {
          "key": "cornering_headlights",
          "label": "Faruri directionale"
        },
        {
          "key": "daytime_running_lights",
          "label": "Lumini de zi"
        },
        {
          "key": "led_daytime_running_lights",
          "label": "Lumini de zi LED"
        },
        {
          "key": "fog_lamps",
          "label": "Faruri ceata"
        },
        {
          "key": "led_fog_lamps",
          "label": "Faruri ceata LED"
        },
        {
          "key": "led_rear_lights",
          "label": "Stopuri LED"
        },
        {
          "key": "startstop_system",
          "label": "Sistem Start/Stop"
        },
        {
          "key": "tyre_pressure_control",
          "label": "Senzori presiune roti"
        },
        {
          "key": "power_steering",
          "label": "Servodirectie"
        }
      ]
    },
    {
      "key": "performance_and_tuning",
      "label": "Performanta",
      "values": [
        {
          "key": "alloy_wheels_type",
          "label": "Jante aliaj 17"
        },
        {
          "key": "tyre_type",
          "label": "Cauciucuri all season"
        },
        {
          "key": "runflat_tyres",
          "label": "Cauciucuri Run-flat"
        },
        {
          "key": "comfort_suspension",
          "label": "Suspensie confort"
        },
        {
          "key": "sport_suspension",
          "label": "Suspensie sport"
        },
        {
          "key": "adjustable_suspension",
          "label": "Suspensie reglabila"
        }
      ]
    },
    {
      "key": "security",
      "label": "Siguranta",
      "values": [
        {
          "key": "antilock_brake_system",
          "label": "ABS"
        },
        {
          "key": "esp",
          "label": "ESP"
        },
        {
          "key": "distribution_of_braking_force_electronically",
          "label": "EBD"
        },
        {
          "key": "rear_cross_traffic_alert",
          "label": "Sistem avertizare marsarier"
        },
        {
          "key": "driver_airbag",
          "label": "Airbag sofer"
        },
        {
          "key": "passenger_airbag",
          "label": "Airbag scaun pasager"
        },
        {
          "key": "knee_airbag_driver",
          "label": "Airbag genunchi sofer"
        },
        {
          "key": "knee_airbag_passenger",
          "label": "Airbag genunchi pasager"
        },
        {
          "key": "head_airbags_front",
          "label": "Airbag-uri cap fata"
        },
        {
          "key": "central_airbag_driver_and_passenger",
          "label": "Airbag central sofer si pasager"
        },
        {
          "key": "rear_transversal_curtain_airbag",
          "label": "Airbag cortina spate"
        },
        {
          "key": "child_seat_fixation",
          "label": "Isofix"
        }
      ]
    }
  ],
  "created_at": "2026-01-12T08:18:16Z",
  "details": [
    {
      "key": "make",
      "label": "Marca",
      "value": "BMW",
      "href": "https://www.autovit.ro/autoturisme/bmw",
      "group": "basic_information",
      "overview_order": null,
      "overview_e_v_order": null,
      "description": null
    },
    {
      "key": "model",
      "label": "Model",
      "value": "Seria 3",
      "href": "https://www.autovit.ro/autoturisme/bmw/seria-3",
      "group": "basic_information",
      "overview_order": null,
      "overview_e_v_order": null,
      "description": null
    },
    {
      "key": "version",
      "label": "Versiune",
      "value": "330e iPerformance Advantage",
      "href": "https://www.autovit.ro/autoturisme/bmw/seria-3/ver-330e-iperformance-advantage",
      "group": "basic_information",
      "overview_order": null,
      "overview_e_v_order": null,
      "description": null
    },
    {
      "key": "color",
      "label": "Culoare",
      "value": "Negru",
      "href": "https://www.autovit.ro/autoturisme/bmw/seria-3/ver-330e-iperformance-advantage?search%5Bfilter_enum_color%5D%5B0%5D=black",
      "group": "basic_information",
      "overview_order": null,
      "overview_e_v_order": null,
      "description": null
    },
    {
      "key": "door_count",
      "label": "Numar de portiere",
      "value": "4",
      "href": "https://www.autovit.ro/autoturisme/bmw/seria-3/ver-330e-iperformance-advantage?search%5Bfilter_enum_door_count%5D%5B0%5D=4",
      "group": "basic_information",
      "overview_order": null,
      "overview_e_v_order": null,
      "description": null
    },
    {
      "key": "nr_seats",
      "label": "Numar locuri",
      "value": "5",
      "group": "basic_information",
      "overview_order": null,
      "overview_e_v_order": null,
      "description": null
    },
    {
      "key": "year",
      "label": "Anul producției",
      "value": "2018",
      "group": "basic_information",
      "overview_order": null,
      "overview_e_v_order": null,
      "description": null
    },
    {
      "key": "fuel_type",
      "label": "Combustibil",
      "value": "Hibrid Plug-In",
      "href": null,
      "group": "technical_specs",
      "overview_order": 1,
      "overview_e_v_order": null,
      "description": null
    },
    {
      "key": "engine_capacity",
      "label": "Capacitate cilindrica",
      "value": "1 998 cm3",
      "href": null,
      "group": "technical_specs",
      "overview_order": 4,
      "overview_e_v_order": null,
      "description": null
    },
    {
      "key": "engine_power",
      "label": "Putere",
      "value": "251 CP",
      "href": null,
      "group": "technical_specs",
      "overview_order": 5,
      "overview_e_v_order": null,
      "description": null
    },
    {
      "key": "body_type",
      "label": "Tip Caroserie",
      "value": "Sedan",
      "href": null,
      "group": "technical_specs",
      "overview_order": 3,
      "overview_e_v_order": null,
      "description": null
    },
    {
      "key": "colour_type",
      "label": "Optiuni culoare",
      "value": "Metalizata",
      "href": null,
      "group": "technical_specs",
      "overview_order": null,
      "overview_e_v_order": null,
      "description": null
    },
    {
      "key": "gearbox",
      "label": "Cutie de viteze",
      "value": "Automata",
      "href": null,
      "group": "technical_specs",
      "overview_order": 2,
      "overview_e_v_order": null,
      "description": null
    },
    {
      "key": "transmission",
      "label": "Transmisie",
      "value": "Spate",
      "href": null,
      "group": "technical_specs",
      "overview_order": null,
      "overview_e_v_order": null,
      "description": null
    },
    {
      "key": "pollution_standard",
      "label": "Norma de poluare",
      "value": "Euro 6b",
      "href": null,
      "group": "technical_specs",
      "overview_order": null,
      "overview_e_v_order": null,
      "description": null
    },
    {
      "key": "country_origin",
      "label": "Tara de origine",
      "value": "Belgia",
      "href": null,
      "group": "condition_history",
      "overview_order": 6,
      "overview_e_v_order": null,
      "description": null
    },
    {
      "key": "mileage",
      "label": "Km",
      "value": "168 000 km",
      "href": null,
      "group": "condition_history",
      "overview_order": 0,
      "overview_e_v_order": null,
      "description": null
    },
    {
      "key": "new_used",
      "label": "Stare",
      "value": "Utilizat",
      "href": null,
      "group": "condition_history",
      "overview_order": null,
      "overview_e_v_order": null,
      "description": null
    },
    {
      "key": "date_registration",
      "label": "Data primei inmatriculari",
      "value": "KmgnPFPC4DiLmBG67xgPxMZhZJqn+YINDxo=.1.CaPlQ7xJUDfm1FSx+2YN1g==",
      "href": null,
      "group": "condition_history",
      "overview_order": null,
      "overview_e_v_order": null,
      "description": null
    },
    {
      "key": "original_owner",
      "label": "Primul proprietar (de nou)",
      "value": "Da",
      "href": null,
      "group": "condition_history",
      "overview_order": null,
      "overview_e_v_order": null,
      "description": "Indică faptul că vehiculul este vândut de primul proprietar, ceea ce presupune în general o mai bună posibilitate de urmărire a istoricului și întreținerii acestuia."
    },
    {
      "key": "service_record",
      "label": "Carte de service",
      "value": "Da",
      "href": null,
      "group": "condition_history",
      "overview_order": null,
      "overview_e_v_order": null,
      "description": "Certifică întreținerea vehiculului într-un service autorizat, conform standardelor producătorului."
    }
  ],
  "parameters_dict": {
    "catalog_urn": {
      "label": "catalog_urn",
      "values": [
        {
          "value": "orn:autovitro:catalog:eurotax_de-10133952",
          "label": "orn:autovitro:catalog:eurotax_de-10133952"
        }
      ]
    },
    "is_imported_car": {
      "label": "is_imported_car",
      "values": [
        {
          "value": "1",
          "label": "Da"
        }
      ]
    },
    "damaged": {
      "label": "damaged",
      "values": [
        {
          "value": "0",
          "label": "Nu"
        }
      ]
    },
    "rhd": {
      "label": "rhd",
      "values": [
        {
          "value": "0",
          "label": "Nu"
        }
      ]
    },
    "make": {
      "label": "make",
      "values": [
        {
          "value": "bmw",
          "label": "BMW"
        }
      ]
    },
    "model": {
      "label": "model",
      "values": [
        {
          "value": "seria-3",
          "label": "Seria 3"
        }
      ]
    },
    "version": {
      "label": "version",
      "values": [
        {
          "value": "ver-330e-iperformance-advantage",
          "label": "330e iPerformance Advantage"
        }
      ]
    },
    "year": {
      "label": "year",
      "values": [
        {
          "value": "2018",
          "label": "2018"
        }
      ]
    },
    "mileage": {
      "label": "mileage",
      "values": [
        {
          "value": "168000",
          "label": "168 000 km"
        }
      ]
    },
    "fuel_type": {
      "label": "fuel_type",
      "values": [
        {
          "value": "plugin-hybrid",
          "label": "Hibrid Plug-In"
        }
      ]
    },
    "engine_power": {
      "label": "engine_power",
      "values": [
        {
          "value": "251",
          "label": "251 CP"
        }
      ]
    },
    "engine_capacity": {
      "label": "engine_capacity",
      "values": [
        {
          "value": "1998",
          "label": "1 998 cm3"
        }
      ]
    },
    "transmission": {
      "label": "transmission",
      "values": [
        {
          "value": "rear-wheel",
          "label": "Spate"
        }
      ]
    },
    "pollution_standard": {
      "label": "pollution_standard",
      "values": [
        {
          "value": "euro-6b",
          "label": "Euro 6b"
        }
      ]
    },
    "particle_filter": {
      "label": "particle_filter",
      "values": [
        {
          "value": "1",
          "label": "Da"
        }
      ]
    },
    "bluetooth_interface": {
      "label": "bluetooth_interface",
      "values": [
        {
          "value": "1",
          "label": "Da"
        }
      ]
    },
    "gearbox": {
      "label": "gearbox",
      "values": [
        {
          "value": "automatic",
          "label": "Automata"
        }
      ]
    },
    "body_type": {
      "label": "body_type",
      "values": [
        {
          "value": "sedan",
          "label": "Sedan"
        }
      ]
    },
    "door_count": {
      "label": "door_count",
      "values": [
        {
          "value": "4",
          "label": "4"
        }
      ]
    },
    "color": {
      "label": "color",
      "values": [
        {
          "value": "black",
          "label": "Negru"
        }
      ]
    },
    "colour_type": {
      "label": "colour_type",
      "values": [
        {
          "value": "metallic",
          "label": "Metalizata"
        }
      ]
    },
    "radio": {
      "label": "radio",
      "values": [
        {
          "value": "1",
          "label": "Da"
        }
      ]
    },
    "nr_seats": {
      "label": "nr_seats",
      "values": [
        {
          "value": "5",
          "label": "5"
        }
      ]
    },
    "hands_free_system": {
      "label": "hands_free_system",
      "values": [
        {
          "value": "1",
          "label": "Da"
        }
      ]
    },
    "usb_in": {
      "label": "usb_in",
      "values": [
        {
          "value": "1",
          "label": "Da"
        }
      ]
    },
    "country_origin": {
      "label": "country_origin",
      "values": [
        {
          "value": "b",
          "label": "Belgia"
        }
      ]
    },
    "date_registration": {
      "label": "date_registration",
      "values": [
        {
          "value": "KmgnPFPC4DiLmBG67xgPxMZhZJqn+YINDxo=.1.CaPlQ7xJUDfm1FSx+2YN1g==",
          "label": "KmgnPFPC4DiLmBG67xgPxMZhZJqn+YINDxo=.1.CaPlQ7xJUDfm1FSx+2YN1g=="
        }
      ]
    },
    "registered": {
      "label": "registered",
      "values": [
        {
          "value": "0",
          "label": "Nu"
        }
      ]
    },
    "original_owner": {
      "label": "original_owner",
      "values": [
        {
          "value": "1",
          "label": "Da"
        }
      ]
    },
    "service_record": {
      "label": "service_record",
      "values": [
        {
          "value": "1",
          "label": "Da"
        }
      ]
    },
    "navigation_system": {
      "label": "navigation_system",
      "values": [
        {
          "value": "1",
          "label": "Da"
        }
      ]
    },
    "soundsystem": {
      "label": "soundsystem",
      "values": [
        {
          "value": "1",
          "label": "Da"
        }
      ]
    },
    "voice_control_for_vehicle_functions": {
      "label": "voice_control_for_vehicle_functions",
      "values": [
        {
          "value": "1",
          "label": "Da"
        }
      ]
    },
    "air_conditioning_type": {
      "label": "air_conditioning_type",
      "values": [
        {
          "value": "dualzone-automatic-climate-control",
          "label": "Climatronic 2 zone"
        }
      ]
    },
    "upholstery_type": {
      "label": "upholstery_type",
      "values": [
        {
          "value": "leather-upholstery",
          "label": "Tapiterie piele"
        }
      ]
    },
    "sport_seats_front": {
      "label": "sport_seats_front",
      "values": [
        {
          "value": "1",
          "label": "Da"
        }
      ]
    },
    "armrest_front": {
      "label": "armrest_front",
      "values": [
        {
          "value": "1",
          "label": "Da"
        }
      ]
    },
    "armrest_rear": {
      "label": "armrest_rear",
      "values": [
        {
          "value": "1",
          "label": "Da"
        }
      ]
    },
    "leather_steering_wheel": {
      "label": "leather_steering_wheel",
      "values": [
        {
          "value": "1",
          "label": "Da"
        }
      ]
    },
    "sports_steering_wheel": {
      "label": "sports_steering_wheel",
      "values": [
        {
          "value": "1",
          "label": "Da"
        }
      ]
    },
    "steering_wheel_with_radio_operation": {
      "label": "steering_wheel_with_radio_operation",
      "values": [
        {
          "value": "1",
          "label": "Da"
        }
      ]
    },
    "multi_functional_steering_wheel": {
      "label": "multi_functional_steering_wheel",
      "values": [
        {
          "value": "1",
          "label": "Da"
        }
      ]
    },
    "leather_gearshifterswitch": {
      "label": "leather_gearshifterswitch",
      "values": [
        {
          "value": "1",
          "label": "Da"
        }
      ]
    },
    "keyless_entry": {
      "label": "keyless_entry",
      "values": [
        {
          "value": "1",
          "label": "Da"
        }
      ]
    },
    "keyless_go": {
      "label": "keyless_go",
      "values": [
        {
          "value": "1",
          "label": "Da"
        }
      ]
    },
    "keyless_engine_start": {
      "label": "keyless_engine_start",
      "values": [
        {
          "value": "1",
          "label": "Da"
        }
      ]
    },
    "rain_sensor": {
      "label": "rain_sensor",
      "values": [
        {
          "value": "1",
          "label": "Da"
        }
      ]
    },
    "power_windows_front": {
      "label": "power_windows_front",
      "values": [
        {
          "value": "1",
          "label": "Da"
        }
      ]
    },
    "power_windows_rear": {
      "label": "power_windows_rear",
      "values": [
        {
          "value": "1",
          "label": "Da"
        }
      ]
    },
    "energy_recovery_system": {
      "label": "energy_recovery_system",
      "values": [
        {
          "value": "1",
          "label": "Da"
        }
      ]
    },
    "quick_charging_function": {
      "label": "quick_charging_function",
      "values": [
        {
          "value": "1",
          "label": "Da"
        }
      ]
    },
    "vehicle_charging_cable": {
      "label": "vehicle_charging_cable",
      "values": [
        {
          "value": "1",
          "label": "Da"
        }
      ]
    },
    "cruisecontrol_type": {
      "label": "cruisecontrol_type",
      "values": [
        {
          "value": "cruise-control",
          "label": "Pilot automat"
        }
      ]
    },
    "headlight_lamp_type": {
      "label": "headlight_lamp_type",
      "values": [
        {
          "value": "led-front-dim-light",
          "label": "Faruri LED"
        }
      ]
    },
    "park_distance_control_rear": {
      "label": "park_distance_control_rear",
      "values": [
        {
          "value": "1",
          "label": "Da"
        }
      ]
    },
    "door_mirror_electrically_adjustable_in_general": {
      "label": "door_mirror_electrically_adjustable_in_general",
      "values": [
        {
          "value": "1",
          "label": "Da"
        }
      ]
    },
    "door_mirrors_heated": {
      "label": "door_mirrors_heated",
      "values": [
        {
          "value": "1",
          "label": "Da"
        }
      ]
    },
    "door_mirrors_electrically_foldable": {
      "label": "door_mirrors_electrically_foldable",
      "values": [
        {
          "value": "1",
          "label": "Da"
        }
      ]
    },
    "speed_limiter": {
      "label": "speed_limiter",
      "values": [
        {
          "value": "1",
          "label": "Da"
        }
      ]
    },
    "traction_control": {
      "label": "traction_control",
      "values": [
        {
          "value": "1",
          "label": "Da"
        }
      ]
    },
    "hill_descent_control": {
      "label": "hill_descent_control",
      "values": [
        {
          "value": "1",
          "label": "Da"
        }
      ]
    },
    "hill_holder": {
      "label": "hill_holder",
      "values": [
        {
          "value": "1",
          "label": "Da"
        }
      ]
    },
    "adaptive_light": {
      "label": "adaptive_light",
      "values": [
        {
          "value": "1",
          "label": "Da"
        }
      ]
    },
    "dynamic_directional_lights": {
      "label": "dynamic_directional_lights",
      "values": [
        {
          "value": "1",
          "label": "Da"
        }
      ]
    },
    "headlamp_wash": {
      "label": "headlamp_wash",
      "values": [
        {
          "value": "1",
          "label": "Da"
        }
      ]
    },
    "cornering_headlights": {
      "label": "cornering_headlights",
      "values": [
        {
          "value": "1",
          "label": "Da"
        }
      ]
    },
    "daytime_running_lights": {
      "label": "daytime_running_lights",
      "values": [
        {
          "value": "1",
          "label": "Da"
        }
      ]
    },
    "led_daytime_running_lights": {
      "label": "led_daytime_running_lights",
      "values": [
        {
          "value": "1",
          "label": "Da"
        }
      ]
    },
    "fog_lamps": {
      "label": "fog_lamps",
      "values": [
        {
          "value": "1",
          "label": "Da"
        }
      ]
    },
    "led_fog_lamps": {
      "label": "led_fog_lamps",
      "values": [
        {
          "value": "1",
          "label": "Da"
        }
      ]
    },
    "led_rear_lights": {
      "label": "led_rear_lights",
      "values": [
        {
          "value": "1",
          "label": "Da"
        }
      ]
    },
    "startstop_system": {
      "label": "startstop_system",
      "values": [
        {
          "value": "1",
          "label": "Da"
        }
      ]
    },
    "tyre_pressure_control": {
      "label": "tyre_pressure_control",
      "values": [
        {
          "value": "1",
          "label": "Da"
        }
      ]
    },
    "power_steering": {
      "label": "power_steering",
      "values": [
        {
          "value": "1",
          "label": "Da"
        }
      ]
    },
    "alloy_wheels_type": {
      "label": "alloy_wheels_type",
      "values": [
        {
          "value": "light-alloy-wheels-17",
          "label": "Jante aliaj 17"
        }
      ]
    },
    "tyre_type": {
      "label": "tyre_type",
      "values": [
        {
          "value": "all-season-tyres",
          "label": "Cauciucuri all season"
        }
      ]
    },
    "runflat_tyres": {
      "label": "runflat_tyres",
      "values": [
        {
          "value": "1",
          "label": "Da"
        }
      ]
    },
    "comfort_suspension": {
      "label": "comfort_suspension",
      "values": [
        {
          "value": "1",
          "label": "Da"
        }
      ]
    },
    "sport_suspension": {
      "label": "sport_suspension",
      "values": [
        {
          "value": "1",
          "label": "Da"
        }
      ]
    },
    "adjustable_suspension": {
      "label": "adjustable_suspension",
      "values": [
        {
          "value": "1",
          "label": "Da"
        }
      ]
    },
    "antilock_brake_system": {
      "label": "antilock_brake_system",
      "values": [
        {
          "value": "1",
          "label": "Da"
        }
      ]
    },
    "esp": {
      "label": "esp",
      "values": [
        {
          "value": "1",
          "label": "Da"
        }
      ]
    },
    "distribution_of_braking_force_electronically": {
      "label": "distribution_of_braking_force_electronically",
      "values": [
        {
          "value": "1",
          "label": "Da"
        }
      ]
    },
    "rear_cross_traffic_alert": {
      "label": "rear_cross_traffic_alert",
      "values": [
        {
          "value": "1",
          "label": "Da"
        }
      ]
    },
    "driver_airbag": {
      "label": "driver_airbag",
      "values": [
        {
          "value": "1",
          "label": "Da"
        }
      ]
    },
    "passenger_airbag": {
      "label": "passenger_airbag",
      "values": [
        {
          "value": "1",
          "label": "Da"
        }
      ]
    },
    "knee_airbag_driver": {
      "label": "knee_airbag_driver",
      "values": [
        {
          "value": "1",
          "label": "Da"
        }
      ]
    },
    "knee_airbag_passenger": {
      "label": "knee_airbag_passenger",
      "values": [
        {
          "value": "1",
          "label": "Da"
        }
      ]
    },
    "head_airbags_front": {
      "label": "head_airbags_front",
      "values": [
        {
          "value": "1",
          "label": "Da"
        }
      ]
    },
    "central_airbag_driver_and_passenger": {
      "label": "central_airbag_driver_and_passenger",
      "values": [
        {
          "value": "1",
          "label": "Da"
        }
      ]
    },
    "rear_transversal_curtain_airbag": {
      "label": "rear_transversal_curtain_airbag",
      "values": [
        {
          "value": "1",
          "label": "Da"
        }
      ]
    },
    "child_seat_fixation": {
      "label": "child_seat_fixation",
      "values": [
        {
          "value": "1",
          "label": "Da"
        }
      ]
    },
    "version_label": {
      "label": "version_label",
      "values": [
        {
          "value": "330e iPerformance Advantage",
          "label": "330e iPerformance Advantage"
        }
      ]
    },
    "autorenew": {
      "label": "autorenew",
      "values": [
        {
          "value": "0",
          "label": "Nu"
        }
      ]
    },
    "new_used": {
      "label": "new_used",
      "values": [
        {
          "value": "used",
          "label": "Utilizat"
        }
      ]
    }
  },
  "ad_features": [
    "topads",
    "export_olx"
  ],
  "packages": [
    "Platinum Plus"
  ],
  "category": {
    "code": "autoturisme",
    "id": 29,
    "name": "Autoturisme",
    "uri_path": "autoturisme"
  },
  "is_parts": false,
  "is_used_car": true,
  "verified_car": false,
  "verified_car_fields": null,
  "details_groups": [
    {
      "key": "basic_information",
      "label": "Informații de bază"
    },
    {
      "key": "ev_specs",
      "label": "ev_specs"
    },
    {
      "key": "technical_specs",
      "label": "Specificații tehnice"
    },
    {
      "key": "condition_history",
      "label": "Stare și istoric"
    },
    {
      "key": "financial_information",
      "label": "Finanțare"
    }
  ],
  "ad_from_ad_core": true,
  "value_added_services": [
    {
      "__typename": "AdValueAddedService",
      "name": "topads",
      "validity": "2026-02-11T08:15:17Z",
      "applied_at": null,
      "exported_ad_id": null
    },
    {
      "__typename": "AdValueAddedService",
      "name": "export_olx",
      "validity": "2026-02-11T08:15:16Z",
      "applied_at": null,
      "exported_ad_id": "298043680"
    }
  ],
  "original_created_at": "2026-01-12T08:14:59Z",
  "updated_at": "2026-01-12T08:14:59Z"
}
]
```

The scraper returns comprehensive vehicle data with each field serving specific automotive intelligence purposes:

- **ID**: Unique listing identifier within Autovit.ro system. *Essential for tracking specific vehicles, avoiding duplicates, and monitoring listing changes over time.*
- **Status**: Current listing status (active, sold, expired). *Critical for inventory tracking and understanding market velocity.*
- **Title**: Vehicle listing title typically including make, model, and variant. *Quick vehicle identification for database entries and search indexing.*
- **URL**: Direct link to the vehicle listing page. *Reference for verification, additional research, and customer redirects.*
- **Images**: Array of vehicle image URLs. *Visual assessment of vehicle condition, creating rich listings, and quality verification.*
- **Price**: Listed vehicle price in Romanian Lei (RON). *Core data for pricing analysis, market trends, competitive positioning, and valuation models.*
- **Main Features**: Key vehicle highlights (mileage, year, fuel type, transmission). *Primary specifications for quick filtering and initial qualification.*
- **Phone Numbers**: Seller contact numbers. *Direct outreach for dealerships, lead generation, and purchase inquiries.*
- **Badges**: Special indicators (verified, urgent, top offer, dealership). *Quality signals, seller type identification, and listing prioritization.*
- **Description**: Full text description provided by seller. *Detailed vehicle condition information, seller notes, and additional features not in structured fields.*
- **Seller**: Seller information including name, type (private/dealer), location. *Seller profiling, geographic analysis, and dealership tracking.*
- **Equipment**: Complete list of vehicle equipment and features. *Detailed feature analysis, equipment popularity research, and value assessment.*
- **Created At**: Listing creation timestamp. *Market velocity analysis, inventory age tracking, and time-on-market calculations.*
- **Details**: Comprehensive technical specifications. *Complete vehicle data for technical analysis and specification comparisons.*
- **Parameters Dict**: Structured dictionary of all vehicle parameters. *Standardized data format for database integration and automated processing.*
- **Ad Features**: Listing-specific features and enhancements. *Understanding seller investment in listing visibility.*
- **Packages**: Factory equipment packages included with vehicle. *Trim level identification and package popularity analysis.*
- **Category**: Vehicle category classification. *Segmentation for market analysis by vehicle type.*
- **Is Parts**: Boolean indicating if listing is for parts only. *Filtering out non-whole vehicle listings.*
- **Is Used Car**: Boolean indicating used vs. new vehicle. *Market segmentation between new and used car markets.*
- **Verified Car**: Boolean indicating verified vehicle status. *Quality indicator showing professional inspection completion.*
- **Verified Car Fields**: Specific fields verified during inspection. *Detailed verification scope for quality assessment.*
- **Details Groups**: Grouped technical specifications for organized presentation. *Structured data organization for display and analysis.*
- **Ad From Ad Core**: Core advertisement metadata. *Platform-specific listing information.*
- **Value Added Services**: Additional services offered with vehicle (warranty, financing). *Understanding seller service offerings and value propositions.*
- **Original Created At**: Original listing creation date if relisted. *Tracking listing history and reposting patterns.*
- **Updated At**: Last update timestamp. *Monitoring active listing management and price changes.*

Each field serves specific purposes in automotive market analysis, competitive pricing intelligence, inventory management, and used car market research workflows.

## Usage Guide

### Setting Up Vehicle Data Extraction

**Step 1: Identify Target Vehicle Listings**

Navigate to Autovit.ro and locate specific vehicle listings you want to scrape. You can:

- Search by make, model, year, or other criteria
- Browse dealer inventory pages
- Track specific vehicles of interest
- Monitor competitor listings

Copy the full URL from individual vehicle detail pages (not search results pages).

**Step 2: Configure Your Input**

Create your JSON configuration with the vehicle detail page URLs:

```
{
  "urls": [
    "https://www.autovit.ro/autoturisme/anunt/bmw-seria-3-ver-330e-iperformance-advantage-ID7HKRTA.html",
    "https://www.autovit.ro/autoturisme/anunt/audi-a4-ID8HMNP2.html"
  ],
  "max_retries_per_url": 2,
  "proxy": {
    "useApifyProxy": true,
    "apifyProxyGroups": ["RESIDENTIAL"],
    "apifyProxyCountry": "RO"
  }
}
```

**Step 3: Configure Proxy Settings**

For optimal results:

- Enable residential proxies for Romanian site access
- Set `apifyProxyCountry` to `"RO"` for local proxies
- This reduces blocking and improves reliability

**Step 4: Set Retry Parameters**

Configure `max_retries_per_url` based on your needs:

- Default of 2 works for most scenarios
- Increase for unstable connections
- Reduce for faster execution when reliability is high

### Best Practices

**URL Management:**

- Use complete URLs including query parameters
- Test URLs individually before batch processing
- Verify URLs are for detail pages, not search results
- Keep backup lists of target vehicle URLs
- Monitor for expired or removed listings

**Proxy Configuration:**

- Always use Romanian residential proxies for best access
- Rotate proxies for large-scale extraction
- Monitor for blocked requests and adjust settings
- Consider time-based delays for high-volume scraping

**Data Collection Strategy:**

- Scrape during off-peak hours for Romanian traffic
- Batch similar vehicle types together
- Track which listings have been scraped
- Schedule regular re-scrapes for price monitoring
- Implement deduplication by vehicle ID

**Error Handling:**

- Review failed URLs for pattern identification
- Check if listings have been removed or expired
- Verify proxy functionality for Romanian access
- Adjust retry settings based on success rates
- Log errors for analysis and optimization

### Common Troubleshooting

**Access Issues:**

- Verify Romanian proxy configuration
- Check if listings are still active
- Ensure complete URLs with proper parameters
- Test URLs in browser first
- Consider rate limiting adjustments

**Data Quality:**

- Validate extracted specifications match source
- Check for missing critical fields (price, mileage)
- Verify phone number formatting
- Ensure image URLs are accessible
- Cross-reference sample outputs with actual listings

**Performance Optimization:**

- Adjust retry limits based on observed failure rates
- Use appropriate batch sizes for your infrastructure
- Monitor extraction time per listing
- Implement parallel processing for large lists
- Track success rates and optimize accordingly

## Benefits and Applications

The Autovit.ro Car Details Scraper transforms automotive market research from manual data collection to automated intelligence gathering, saving dealerships and analysts hundreds of hours.

**Primary Applications:**

**Competitive Pricing Analysis:** Dealerships can monitor competitor pricing for similar vehicles, identify pricing trends by make/model/year, adjust inventory pricing based on market data, and optimize pricing strategies based on regional competition.

**Inventory Intelligence:** Track competitor inventory levels and turnover, identify popular vehicle configurations and equipment packages, analyze market availability by vehicle type, and spot emerging market trends in real-time.

**Market Research:** Conduct comprehensive analysis of Romanian used car market, track pricing trends over time, identify regional price variations, analyze equipment popularity and value impact, and generate market reports for automotive industry stakeholders.

**Lead Generation for Dealerships:** Identify private sellers for trade-in opportunities, find underpriced vehicles for resale, monitor dealer-to-dealer opportunities, and build targeted acquisition lists based on specific criteria.

**Price Comparison Services:** Build comprehensive automotive pricing databases, enable consumer price comparison tools, track price changes and market dynamics, and provide accurate market value estimates.

**Automotive Data Aggregation:** Create centralized Romanian vehicle listing databases, power automotive search engines and apps, enable API services for automotive data, and support automotive marketplace platforms.

**The scraper provides competitive advantages through:**

- Comprehensive vehicle specification extraction including all technical details
- Seller contact information for direct outreach opportunities
- Verified car status indicating professional inspection
- Price tracking capabilities for market trend analysis
- Equipment and package data for feature popularity research
- Timestamp data enabling market velocity calculations

The structured output integrates with automotive CRM systems, pricing intelligence platforms, inventory management tools, and market analysis software, enabling immediate activation for competitive intelligence, pricing optimization, and market research.

## Conclusion

The Autovit.ro Car Details Scraper transforms automotive market intelligence gathering from time-consuming manual research into efficient automated data collection. By providing structured access to Romania's largest automotive marketplace, it empowers dealerships, analysts, and automotive professionals to make data-driven decisions about pricing, inventory, and market strategy.

Whether you're monitoring competitor pricing, analyzing market trends, building comprehensive automotive databases, or conducting detailed vehicle research, this scraper delivers the systematic extraction capabilities needed to stay competitive in Romania's dynamic automotive market.

Ready to streamline your automotive data collection? Start extracting valuable vehicle intelligence from Autovit.ro today and transform your market analysis capabilities.

# Related Actors

- [**autovit.ro Cars Search Scraper**](https://apify.com/ecomscrape/autovit-cars-search-scraper): A specialized data extraction tool engineered to harvest detailed cars information from autovit's cars marketplace.

# Your feedback

We are always working to improve Actors' performance. So, if you have any technical feedback about autovit.com Automotive Details Scraper or simply found a bug, please create an issue on the Actor's Issues tab in Apify Console.