[Crunchbase Companies Scraper](https://apify.com/pratikdani/crunchbase-companies-scraper?fpr=data)

## Overview

The Crunchbase Companies Overview Actor is a powerful tool that extracts comprehensive company information from Crunchbase URLs. It provides detailed insights about companies including their basic information, financial data, social presence, web traffic statistics, and technological stack.
Interested in using this scraper? Get it here: [Crunchbase Companies Scraper](https://apify.com/pratikdani/crunchbase-companies-scraper).

## Features

- Complete company profile extraction
- Real-time data scraping
- Multiple data points including financial metrics, social media presence, and web traffic
- Technology stack analysis
- News and media coverage
- Geographical and regional information
- Employee data and company size information

## Output Fields

| Field Name | Type | Description |
| --- | --- | --- |
| name | `string` | Company name |
| url | `link` | Brief company description |
| id | `string` | Detailed company description |
| cb_rank | `number` | Company founding date |
| region | `string` | Type of company (e.g., for_profit) |
| about | `string` | Current operating status |
| industries | `array` | Company's IPO status |
| operating_status | `string` | Company's website URL |
| company_type | `string` or `null` | Primary contact email |
| social_media_links | `array` | Contact phone number |
| founded_date | `string` | Complete company address |
| num_employees | `string` | Country code of headquarters |
| country_code | `string` | Regional location |
| website | `string` | List of industries the company operates in |
| contact_email | `string` | Employee count range |
| contact_phone | `string | Crunchbase ranking |
| featured_list | `array` | Monthly website visitors |
| full_description | `string` | Growth rate of monthly visits |
| type | `string` | Detailed Semrush traffic metrics |
| uuid | `string` | Technology usage statistics |
| active_tech_count | `number` | Technologies used by the company |
| builtwith_num_technologies_used | `number` | Company's social media profiles |
| builtwith_tech | `array` | Recent news articles about the company |
| ipo_status | `string` or `null` | Company's products and services |
| similar_companies | `array` | Related companies |
| image | `link` | Company name |
| monthly_visits | `number` | Brief company description |
| semrush_visits_latest_month | `number` | Detailed company description |
| semrush_last_updated | `string` | Company founding date |
| monthly_visits_growth | `number` | Type of company (e.g., for_profit) |
| semrush_visits_mom_pct | `number` | Current operating status |
| num_contacts | `string` or `null` | Company's IPO status |
| num_contacts_linkedin | `string` or `null` | Company's website URL |
| num_employee_profiles | `number` | Primary contact email |
| total_active_products | `string` or `null` | Contact phone number |
| num_news | `number` | Complete company address |
| funding_rounds | `string` or `null` | Country code of headquarters |
| bombora_last_updated | `string` or `null` | Regional location |
| num_investors | `string` or `null` | List of industries the company operates in |
| legal_name | `string` or `null` | Employee count range |
| num_event_appearances | `number` | Crunchbase ranking |
| num_acquisitions | `string` or `null` | Monthly website visitors |
| num_investments | `string` or `null` | Growth rate of monthly visits |
| num_advisor_positions | `string` or `null` | Detailed Semrush traffic metrics |
| num_exits | `string` or `null` | Technology usage statistics |
| num_investments_lead | `string` or `null` | Technologies used by the company |
| num_sub_organizations | `string` or `null` | Company's social media profiles |
| num_alumni | `string` or `null` | Recent news articles about the company |
| num_diversity_spotlight_investments | `string` or `null` | Company's products and services |
| num_founder_alumni | `string` or `null` | Related companies |
| num_funds | `string` or `null` | Company name |
| stock_symbol | `string` or `null` | Brief company description |
| location | `array` | Detailed company description |
| address | `string` | Company founding date |
| contacts | `string` or `null` | Type of company (e.g., for_profit) |
| current_employees | `string` or `null` | Current operating status |
| semrush_location_list | `array` | Company's IPO status |
| siftery_products | `string` or `null` | Company's website URL |
| funding_rounds_list | `string` or `null` | Primary contact email |
| bombora | `string` or `null` | Contact phone number |
| investors | `string` or `null` | Complete company address |
| event_appearances | `array` | Country code of headquarters |
| acquisitions | `string` or `null` | Regional location |
| funds_raised | `string` or `null` | List of industries the company operates in |
| investments | `string` or `null` | Employee count range |
| apptopia | `string` or `null` | Crunchbase ranking |
| current_advisors | `string` or `null` | Monthly website visitors |
| exits | `string` or `null` | Growth rate of monthly visits |
| leadership_hire | `string` or `null` | Detailed Semrush traffic metrics |
| sub_organizations | `string` or `null` | Technology usage statistics |
| alumni | `string` or `null` | Technologies used by the company |
| diversity_investments | `string` or `null` | Company's social media profiles |
| funds_list | `string` or `null` | Recent news articles about the company |
| layoff | `string` or `null` | Company's products and services |
| news | `array` | Related companies |
| aberdeen_it_spend | `string` or `null` | Company name |
| headquarters_regions | `array` | Brief company description |
| financials_highlights | `string` or `null` | Detailed company description |
| ipo_fields | `string` or `null` | Company founding date |
| ipqwery | `string` or `null` | Type of company (e.g., for_profit) |
| overview_highlights | `object` | Current operating status |
| people_highlights | `string` or `null` | Company's IPO status |
| technology_highlights | `object` | Company's website URL |
| founders | `string` or `null` | Primary contact email |
| funds_total | `string` or `null` | Contact phone number |
| acquired_by | `string` or `null` | Complete company address |
| investor_type | `string` | Country code of headquarters |
| investment_stage | `string` or `null` | Regional location |
| sub_organization_of | `string` or `null` | List of industries the company operates in |
| apptopia_total_downloads | `string` or `null` | Employee count range |
| apptopia_total_downloads_mom_pct | `string` or `null` | Crunchbase ranking |
| web_traffic_by_semrush | `object` | Monthly website visitors |
| products_and_services | `string` or `null` | Growth rate of monthly visits |

## Possible Usage

1. **Market Research**

- Competitive analysis
- Industry trends identification
- Market penetration studies
2. **Investment Analysis**

- Due diligence
- Company valuation
- Market positioning
3. **Sales and Lead Generation**

- Target company identification
- Lead qualification
- Contact information gathering
4. **Technology Stack Analysis**

- Understanding company infrastructure
- Technology adoption patterns
- Integration opportunities

## Example Output

```
[
  {
    "name": "Venture Capital Magazin",
    "url": "https://www.crunchbase.com/organization/venture-capital-magazin",
    "id": "venture-capital-magazin",
    "cb_rank": 31703,
    "region": "EU",
    "about": "Venture Capital Magazine is the platform for entrepreneurs and investors.",
    "industries": [
      {
        "id": "digital-media-2f47",
        "value": "Digital Media"
      },
      {
        "id": "journalism",
        "value": "Journalism"
      },
      {
        "id": "news",
        "value": "News"
      }
    ],
    "operating_status": "active",
    "company_type": null,
    "social_media_links": [
      "http://twitter.com/vc_magazin"
    ],
    "founded_date": "2000-01-01",
    "num_employees": "1-10",
    "country_code": "DE",
    "website": "http://www.vc-magazin.de",
    "contact_email": "inf***c-m***zin******",
    "contact_phone": "+49*** 20***390***",
    "featured_list": [
      {
        "org_funding_total": {
          "currency": "USD",
          "value": 21484255245,
          "value_usd": 21484255245
        },
        "org_num": 4185,
        "org_num_investors": 376,
        "title": "European Union (EU) Venture Capital Investors"
      },
      {
        "org_funding_total": {
          "currency": "USD",
          "value": 25631702179,
          "value_usd": 25631702179
        },
        "org_num": 611,
        "org_num_investors": 251,
        "title": "Bayern Investors"
      },
      {
        "org_funding_total": {
          "currency": "USD",
          "value": 51869005984,
          "value_usd": 51869005984
        },
        "org_num": 7873,
        "org_num_investors": 970,
        "title": "Europe, Middle East, and Africa (EMEA) Venture Capital Investors"
      },
      {
        "org_funding_total": {
          "currency": "USD",
          "value": 44742910329,
          "value_usd": 44742910329
        },
        "org_num": 6616,
        "org_num_investors": 785,
        "title": "Europe Venture Capital Investors"
      }
    ],
    "full_description": "Venture Capital Magazine is the platform for entrepreneurs and investors.",
    "type": "investor",
    "uuid": "8e7425d5-9cd6-a0f5-6006-865527d21e6a",
    "active_tech_count": 135,
    "builtwith_num_technologies_used": 135,
    "builtwith_tech": [
      {
        "name": "SPF",
        "num_companies_using": "940414",
        "technology_category": [
          "mx"
        ]
      },
      {
        "name": "SSL by Default",
        "num_companies_using": "804354",
        "technology_category": [
          "ssl"
        ]
      },
      {
        "name": "Google Tag Manager",
        "num_companies_using": "748991",
        "technology_category": [
          "widgets"
        ]
      },
      {
        "name": "DNSSEC",
        "num_companies_using": "662538",
        "technology_category": [
          "ns"
        ]
      },
      {
        "name": "WordPress",
        "num_companies_using": "608104",
        "technology_category": [
          "cms"
        ]
      },
      {
        "name": "Organization Schema",
        "num_companies_using": "446229",
        "technology_category": [
          "framework"
        ]
      },
      {
        "name": "IPv6",
        "num_companies_using": "445280",
        "technology_category": [
          "server"
        ]
      },
      {
        "name": "Cloudflare CDN",
        "num_companies_using": "418070",
        "technology_category": [
          "cdn"
        ]
      },
      {
        "name": "reCAPTCHA",
        "num_companies_using": "409620",
        "technology_category": [
          "widgets"
        ]
      },
      {
        "name": "Sitelinks Search Box",
        "num_companies_using": "385864",
        "technology_category": [
          "widgets"
        ]
      }
    ],
    "ipo_status": null,
    "similar_companies": [
      {
        "link": "https://www.crunchbase.com/organization/schibsted",
        "name": "Schibsted"
      },
      {
        "link": "https://www.crunchbase.com/organization/ladyboss",
        "name": "Ladyboss"
      },
      {
        "link": "https://www.crunchbase.com/organization/deepr-journalism",
        "name": "deepr journalism"
      },
      {
        "link": "https://www.crunchbase.com/organization/entrepreneur-bg",
        "name": "Entrepreneur.bg"
      },
      {
        "link": "https://www.crunchbase.com/organization/actu-environnement",
        "name": "Actu-Environnement"
      }
    ],
    "image": "https://images.crunchbase.com/image/upload/c_pad,h_170,w_170,f_auto,b_white,q_auto:eco,dpr_4/v1408783087/hw9zjidtnah9l5pktqsm.jpg",
    "monthly_visits": 6333,
    "semrush_visits_latest_month": 6333,
    "semrush_last_updated": "2025-01-13",
    "monthly_visits_growth": -0.53444093214732,
    "semrush_visits_mom_pct": -0.53444093214732,
    "num_contacts": null,
    "num_contacts_linkedin": null,
    "num_employee_profiles": 0,
    "total_active_products": null,
    "num_news": 1,
    "funding_rounds": null,
    "bombora_last_updated": null,
    "num_investors": null,
    "legal_name": null,
    "num_event_appearances": 4,
    "num_acquisitions": null,
    "num_investments": null,
    "num_advisor_positions": null,
    "num_exits": null,
    "num_investments_lead": null,
    "num_sub_organizations": null,
    "num_alumni": null,
    "num_diversity_spotlight_investments": null,
    "num_founder_alumni": null,
    "num_funds": null,
    "stock_symbol": null,
    "location": [
      {
        "name": "Munich",
        "permalink": "munich-bayern"
      },
      {
        "name": "Bayern",
        "permalink": "bayern-germany"
      },
      {
        "name": "Germany",
        "permalink": "germany"
      },
      {
        "name": "Europe",
        "permalink": "europe"
      }
    ],
    "address": "Munich, Bayern, Germany, Europe",
    "contacts": null,
    "current_employees": null,
    "semrush_location_list": [
      {
        "locations": [
          {
            "name": "Germany",
            "permalink": "germany"
          },
          {
            "name": "Europe",
            "permalink": "europe"
          }
        ],
        "rank": 243631,
        "rank_mom_pct": 1.34940549089191,
        "visits_mom_pct": "-0.634050287791578",
        "visits_pct": 0.762987525659245
      },
      {
        "locations": [
          {
            "name": "Austria",
            "permalink": "austria"
          },
          {
            "name": "Europe",
            "permalink": "europe"
          }
        ],
        "rank": 125530,
        "visits_pct": 0.0999526290857414
      },
      {
        "locations": [
          {
            "name": "Norway",
            "permalink": "norway"
          },
          {
            "name": "Europe",
            "permalink": "europe"
          }
        ],
        "rank": 129720,
        "visits_pct": 0.0693194378651508
      },
      {
        "locations": [
          {
            "name": "India",
            "permalink": "india"
          },
          {
            "name": "Asia",
            "permalink": "asia"
          }
        ],
        "rank": 1002216,
        "rank_mom_pct": -0.491864743469816,
        "visits_mom_pct": "0.917525773195876",
        "visits_pct": 0.02936996684036
      },
      {
        "locations": [
          {
            "name": "United States",
            "permalink": "united-states"
          },
          {
            "name": "North America",
            "permalink": "north-america"
          }
        ],
        "rank": 3721025,
        "visits_pct": 0.0194220748460445
      }
    ],
    "siftery_products": null,
    "funding_rounds_list": null,
    "bombora": null,
    "investors": null,
    "event_appearances": [
      {
        "appearance_type": "sponsor",
        "event": "Investor Days Thüringen",
        "event_starts_on": "2022-06-14",
        "image": "vtva7qnxpfhqdkqt9dxr",
        "permalink": "investor-days-thüringen"
      },
      {
        "appearance_type": "sponsor",
        "event": "What is the toolkit of a modern venture capital CFO/COO?",
        "event_starts_on": "2021-10-26",
        "image": "otvzemmlwhdapjmr5c8h",
        "permalink": "what-is-the-toolkit-of-a-modern-venture-capital-cfo-coo"
      },
      {
        "appearance_type": "sponsor",
        "event": "Pirate Summit 2016",
        "event_starts_on": "2016-09-06",
        "image": "v1450681022/bnldupwpqlnokhszajqi.png",
        "permalink": "pirate-summit-2016-201696"
      },
      {
        "appearance_type": "sponsor",
        "event": "NOAH Berlin 2016",
        "event_starts_on": "2016-06-08",
        "image": "v1450672470/fqnrqqhc3vcocaxbirzm.png",
        "permalink": "noah-berlin-2016-201668"
      }
    ],
    "acquisitions": null,
    "funds_raised": null,
    "investments": null,
    "apptopia": null,
    "current_advisors": null,
    "exits": null,
    "leadership_hire": null,
    "sub_organizations": null,
    "alumni": null,
    "diversity_investments": null,
    "funds_list": null,
    "layoff": null,
    "news": [
      {
        "date": "2020-07-20",
        "organization": "Venture Capital Magazin",
        "publisher": "Venture Capital Magazin",
        "thumbnail_url": "https://www.vc-magazin.de/wp-content/uploads/2020/07/VC-20-5Coverbild.jpg",
        "title": "Corporates und Start-ups",
        "url": "https://www.vc-magazin.de/blog/2020/07/20/corporates-und-start-ups/"
      }
    ],
    "aberdeen_it_spend": null,
    "headquarters_regions": [
      {
        "id": "european-union-eu",
        "value": "European Union (EU)"
      },
      {
        "id": "europe-middle-east-africa-emea",
        "value": "Europe, Middle East, and Africa (EMEA)"
      }
    ],
    "financials_highlights": null,
    "ipo_fields": null,
    "ipqwery": null,
    "overview_highlights": {
      "num_org_similarities": 5
    },
    "people_highlights": null,
    "technology_highlights": {
      "builtwith_num_technologies_used": 135,
      "semrush_visits_latest_month": 6333,
      "semrush_visits_mom_pct": -0.53444093214732
    },
    "founders": null,
    "funds_total": null,
    "acquired_by": null,
    "investor_type": "Venture Capital",
    "investment_stage": null,
    "sub_organization_of": null,
    "apptopia_total_downloads": null,
    "apptopia_total_downloads_mom_pct": null,
    "web_traffic_by_semrush": {
      "bounce_rate_growth_pct": -31.17,
      "bounce_rate_pct": 66.22,
      "global_traffic_rank": 2659026,
      "monthly_rank_growth_pct": 53.74,
      "page_views_per_visit": 1.8577,
      "page_views_per_visit_growth_pct": 66,
      "visit_duration": 66,
      "visit_duration_growth_pct": -26.67
    },
    "products_and_services": null
  }
]
```