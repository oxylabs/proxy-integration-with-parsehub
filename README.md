# Proxy Integration With ParseHub

[![Oxylabs promo code](https://raw.githubusercontent.com/oxylabs/product-integrations/refs/heads/master/Affiliate-Universal-1090x275.png)](https://oxylabs.io/pages/gitoxy?utm_source=github&utm_medium=referral&utm_content=proxy-integration-with-parsehub&utm_campaign=banner&groupid=877) 

<a href="https://oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=proxy-integration-with-parsehub&utm_campaign=banner&groupid=877"><img src="https://img.shields.io/badge/🚀_Get_Started-FF6B35?style=for-the-badge" alt="Get started"></a>
<a href="https://developers.oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=proxy-integration-with-parsehub&utm_campaign=banner&groupid=877"><img src="https://img.shields.io/badge/📚_Documentation-4A90E2?style=for-the-badge" alt="Documentation"></a>
<a href="https://dashboard.oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=proxy-integration-with-parsehub&utm_campaign=banner&groupid=877"><img src="https://img.shields.io/badge/📊_Dashboard-2EA44F?style=for-the-badge" alt="Dashboard"></a>
<a href="https://discord.gg/Pds3gBmKMH"><img src="https://img.shields.io/badge/💬_Discord-5865F2?style=for-the-badge" alt="Discord"></a>
<a href="https://www.youtube.com/@oxylabs"><img src="https://img.shields.io/badge/▶️_YouTube-FF0000?style=for-the-badge" alt="YouTube"></a>

- [How to integrate Oxylabs’ proxies with ParseHub](how-to-integrate-oxylabs-proxies-with-parseHub)
    - [Residential Proxies](residential-proxies)
    - [Enterprise Dedicated Datacenter Proxies](enterprise-dedicated-datacenter-proxies)
    - [Self-Service Dedicated Datacenter Proxies](self-service-dedicated-datacenter-proxies)
    - [Datacenter Proxies](datacenter-proxies)
 - [Adding custom proxies to your Parsehub account](adding-custom-proxies-to-your-parsehub-account)
   
[ParseHub](https://www.parsehub.com/) is a convenient low-cost tool for scraping public data from websites. It allows users to extract information to easy-to-read spreadsheets or APIs. In this guide, we'll demonstrate how to integrate ParseHub with Oxylabs proxies and get the best out of this tool. 

- [What is proxy integration with ParseHub?](#what-is-proxy-integration-with-parsehub)
- [Practical use cases](#practical-use-cases)
- [Why choose Oxylabs?](#why-choose-oxylabs)
- [FAQ](#faq)
- [Learn more](#learn-more)
- [Contacts](#contacts)

## What is proxy integration with ParseHub?

ParseHub is a visual web scraping tool: you click through a page in its browser and it records the
selection as a repeatable extraction. Because every run is an ordinary HTTP request underneath,
ParseHub lets you put a custom proxy in front of it, so the requests leave from an address you
choose rather than from ParseHub's own infrastructure.

Proxy integration with ParseHub is therefore a configuration task, not a coding one — you paste a
proxy endpoint and its credentials into the project's settings. This guide gives the exact values
for [Residential Proxies](https://oxylabs.io/products/residential-proxy-pool?utm_source=github&utm_medium=referral&utm_content=proxy-integration-with-parsehub&groupid=877) and for enterprise, self-service and shared
[Datacenter Proxies](https://oxylabs.io/products/datacenter-proxies?utm_source=github&utm_medium=referral&utm_content=proxy-integration-with-parsehub&groupid=877), including how a country is selected in each case.

## How to integrate Oxylabs’ proxies with ParseHub

Settings configuration in ParseHub is a pretty straightforward process. Before getting started, visit Oxylabs [dashboard](https://dashboard.oxylabs.io/en/?utm_source=github&utm_medium=referral&utm_content=proxy-integration-with-parsehub&groupid=877) and add [your IP address](https://oxylabs.io/what-is-my-ip/?utm_source=github&utm_medium=referral&utm_content=proxy-integration-with-parsehub&groupid=877) to the whitelist under [Residential Proxies](https://oxylabs.io/products/residential-proxy-pool?utm_source=github&utm_medium=referral&utm_content=proxy-integration-with-parsehub&groupid=877) > Whitelist. If you haven’t created your user yet, do that in the Residential Proxies > Users section as well. You may need your user credentials for authentication in ParseHub later on. 

For [Datacenter Proxies](https://oxylabs.io/products/datacenter-proxies?utm_source=github&utm_medium=referral&utm_content=proxy-integration-with-parsehub&groupid=877) you should note that the port may be changing due to various reasons, such as Proxy Rotator,  SOCKS connection, using Proxies via whitelist etc. therefore see our Datacenter Proxy documentation for more information. Then, follow the steps below: 

1. [Download ParseHub](https://www.parsehub.com/quickstart) and install it on your computer.

2. Launch ParseHub.

3. Create a new project from your home screen by clicking on the “+ New Project” button.

4. **Insert a URL** from which you would like to scrape public data from. In this example, we’ll use oxylabs.io. Then, press **“Start project on this URL”**.

5. Wait for the  project to be ready and switch to the **“Browse”** mode.

6. Once the **“Browse”** slider **is green**, open the drop-down list on the top-right side and click on **“Preferences”**.

7. Select **“Advanced”**, click on the “Network” tab, and choose “Settings”.

8. Select **“Manual proxy configuration”**. Insert the given details below, for specific proxy type configuration.

### Residential Proxies

**Proxy type**: `HTTP`, `HTTPS`, or `SOCKS5`

**IP/Host**: `pr.oxylabs.io`

**Port**: `7777` 

You can also use country-specific entries. For example, entering ie-pr.oxylabs.io under **IP/Host** and `25000` under **Port** will acquire an Irish exit node. Please refer to our [documentation](https://developers.oxylabs.io/products/proxies/residential-proxies/location-settings/select-country?utm_source=github&utm_medium=referral&utm_content=proxy-integration-with-parsehub&groupid=877) for a complete list of country-specific entry nodes or if you need a [sticky session](https://developers.oxylabs.io/products/proxies/residential-proxies/session-control?utm_source=github&utm_medium=referral&utm_content=proxy-integration-with-parsehub&groupid=877).

8.1. Above is an example of how Residential Proxies can be integrated. For Datacenter proxies, there is only a minor change.

### Enterprise Dedicated Datacenter Proxies

Specify the following if you purchased [Dedicated Datacenter Proxies](https://oxylabs.io/products/datacenter-proxies/dedicated-datacenter-proxies?utm_source=github&utm_medium=referral&utm_content=proxy-integration-with-parsehub&groupid=877) via sales.

**Proxy type**: `HTTP` or `SOCKS5`

**IP/Host**: a specific IP address (e.g., `1.2.3.4`)

**Port**: `60000`

For Enterprise Dedicated Datacenter Proxies, you’ll have to choose an IP address from the acquired list. Visit our [documentation](https://developers.oxylabs.io/proxies/dedicated-datacenter-proxies/enterprise/proxy-lists?utm_source=github&utm_medium=referral&utm_content=proxy-integration-with-parsehub&groupid=877) for more details.

### Self-Service Dedicated Datacenter Proxies

Specify the following if you purchased [Dedicated Datacenter Proxies](https://oxylabs.io/products/datacenter-proxies/dedicated-datacenter-proxies?utm_source=github&utm_medium=referral&utm_content=proxy-integration-with-parsehub&groupid=877) via the dashboard.

**Proxy type**: `HTTP` or `HTTPS`

**IP/Host**: `ddc.oxylabs.io`

**Port**: `8001`

For Self-Service Dedicated Datacenter Proxies, the port indicates the sequential number of an IP address from the acquired list. Check our [documentation](https://developers.oxylabs.io/proxies/dedicated-datacenter-proxies/self-service/proxy-list?utm_source=github&utm_medium=referral&utm_content=proxy-integration-with-parsehub&groupid=877) for more details.

### Datacenter Proxies

Here are the details for the [Datacenter Proxies](https://oxylabs.io/products/datacenter-proxies/shared?utm_source=github&utm_medium=referral&utm_content=proxy-integration-with-parsehub&groupid=877): 

**Proxy type**: `HTTP`

**IP/Host**: `dc.oxylabs.io`

**Port**: `8000`

You can also use a country-specific entry. For example, if you want to rotate United States proxy pool only, use rotating port 8000 together with a parameter country-US in your username: Please refer to our [documentation](https://developers.oxylabs.io/products/proxies/datacenter-proxies/select-country?utm_source=github&utm_medium=referral&utm_content=proxy-integration-with-parsehub&groupid=877) for a complete list of country-specific entry nodes.

If you’re using a Proxy Rotator, put `clientname.oxylabs.io` in the `HTTP` Proxy field and `60000` in the **Port field**. Click **OK** to save the settings.

9. Afterwards, open both a new tab and any website, where you’ll get a message like this (the photo is taken from [Parsehub](https://help.parsehub.com/hc/en-us/articles/115001324853-Adding-Custom-Proxies-to-ParseHub-for-all-Paid-Plans), your exact details will be different.)

## Adding custom proxies to your Parsehub account

1. Once you’ve started your project, go to the settings button at the top and click on it.

2. After seeing the Settings menu pop up, you’ll notice a checkbox right next to the “Rotate IP address” text. Note that this premium Parsehub feature will require you to choose a paid plan.

Further below, the “Custom Proxies” textbox will be present. There you should paste your proxy with the realm which was obtained earlier in the tutorial (the custom proxy provided here is merely an example taken from Parsehub, yours will be different.) 

If you have multiple custom proxies you wish to rotate, all of them can be added to the Custom Proxies field on a new line.

3.After setting these proxies up on your account, you can save and run the project.

That’s it! You’ve successfully integrated Oxylabs Residential or Datacenter Proxies with ParseHub. To make sure it’s working properly, check your IP address on a database such as whatismyipaddress.com. 

To access a full tutorial with images, please click [here](https://oxylabs.io/blog/proxy-integration-with-parsehub?utm_source=github&utm_medium=referral&utm_content=proxy-integration-with-parsehub&groupid=877). 

## Practical use cases

| Use case | What it shows |
| --- | --- |
| Residential Proxies | The residential entry point and the username format ParseHub expects |
| Enterprise Dedicated Datacenter Proxies | A dedicated IP taken from your enterprise proxy list |
| Self-Service Dedicated Datacenter Proxies | The self-service proxy list and its credentials |
| Shared Datacenter Proxies | The shared datacenter endpoint with country targeting |
| Adding proxies in the UI | Where custom proxies are entered in a ParseHub account |
| Session control | Sticky entry nodes, for keeping one IP across a multi-page run |

## Why choose Oxylabs?

- **One of the largest proxy pools on the market:** 175M+ residential IPs across 195 countries, with country, city, state, ZIP, ASN and coordinate-level targeting.
- **Protocols you already use:** HTTP, HTTPS and SOCKS5, authenticated with a username and password or by whitelisting your IP.
- **Stability you can plan around:** an average 99.9% uptime, with 24/7 system maintenance by in-house engineers.
- **Ethically sourced:** the residential pool is built from informed, consenting participants, and Oxylabs is a founding member of the Ethical Web Data Collection Initiative.
- **Support around the clock:** 24/7 support, trusted by 15,000+ clients globally.

To evaluate our products before purchasing, you may request a free trial by submitting an inquiry. Free trials are subject to approval and involve no upfront commitment.

## FAQ

### Which Oxylabs proxies work with ParseHub?

All of them — residential, enterprise and self-service dedicated datacenter, and shared datacenter. The host and username format differ per product and are listed above.

### Where are custom proxies entered in ParseHub?

In the project's settings rather than globally; the [Adding custom proxies](#adding-custom-proxies-to-your-parsehub-account) section shows the screen. ParseHub documents custom proxies as a paid-plan feature.

### How do I keep the same IP across a multi-page run?

Use a sticky session. Residential usernames accept a session identifier that holds one exit node for the session's lifetime — see the [session control documentation](https://developers.oxylabs.io/products/proxies/residential-proxies/session-control?utm_source=github&utm_medium=referral&utm_content=proxy-integration-with-parsehub&groupid=877).

### How do I target a specific country?

Through the username for residential traffic, and through a country-specific entry node for datacenter traffic. Both forms are written out in the sections above.

### Can I target more than one country at a time?

Yes, on Residential and Mobile Proxies. The `cc` parameter takes up to 20 comma-separated ISO 3166-1 alpha-2 country codes, so one proxy entry covers every market in the list rather than one entry per country. Enter `pr.oxylabs.io` under **IP/Host** with port `7777`, and `customer-USERNAME-cc-DE,FR,GB,US,LT` as the username. IPs are spread across the listed countries in proportion to the pool available in each, and the other location parameters do not apply alongside a country list — see the [location settings documentation](https://developers.oxylabs.io/products/proxies/residential-proxies/location-settings?utm_source=github&utm_medium=referral&utm_content=proxy-integration-with-parsehub&groupid=877).

### Is there an alternative to configuring proxies by hand?

Yes — [Web API](https://oxylabs.io/products/web-api?utm_source=github&utm_medium=referral&utm_content=proxy-integration-with-parsehub&groupid=877) handles the request, rendering and retries itself and returns the finished page, so no proxy configuration is involved. It suits pipelines you drive from code rather than from a visual tool.

## Learn more

- [Web API](https://oxylabs.io/products/web-api?utm_source=github&utm_medium=referral&utm_content=proxy-integration-with-parsehub&groupid=877) — managed fetching, rendering and parsing, and its [documentation](https://developers.oxylabs.io/products/web-api?utm_source=github&utm_medium=referral&utm_content=proxy-integration-with-parsehub&groupid=877)
- [Residential Proxies](https://oxylabs.io/products/residential-proxy-pool?utm_source=github&utm_medium=referral&utm_content=proxy-integration-with-parsehub&groupid=877) and [Datacenter Proxies](https://oxylabs.io/products/datacenter-proxies?utm_source=github&utm_medium=referral&utm_content=proxy-integration-with-parsehub&groupid=877)
- [Proxy integration guides](https://github.com/oxylabs/proxy-integrations) — the same setup in other tools and languages
- [Pricing](https://oxylabs.io/products/web-api/scrape/pricing?utm_source=github&utm_medium=referral&utm_content=proxy-integration-with-parsehub&groupid=877)
- [Web scraping tutorials](https://github.com/oxylabs/web-scraping-tutorials) — the full index of Oxylabs tutorial repositories

## Contacts

If you have questions or need support, reach out at [support@oxylabs.io](mailto:support@oxylabs.io), through live chat on the [Oxylabs Dashboard](https://dashboard.oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=proxy-integration-with-parsehub&groupid=877), or join our [Discord community](https://discord.gg/Pds3gBmKMH). You can also watch on [YouTube](https://www.youtube.com/@oxylabs) and follow Oxylabs on [GitHub](https://github.com/oxylabs). For enterprise inquiries, contact your dedicated account manager.
