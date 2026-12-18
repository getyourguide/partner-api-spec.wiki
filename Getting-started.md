This GetYourGuide Partner API provides access to GetYourGuide’s marketplace for tours and activities.
It has a RESTful interface and uses the JSON media format. Access is secured via SSL and an API access token.

## Connecting to the API

The base URL for accessing version 1 of the API is: https://api.getyourguide.com/1/. Configuration information, such as compatibility with the current client, can be accessed at: https://api.getyourguide.com/configuration/1.


**Two headers are required to be passed with each request:**

| Headers        | Description |
| -------------- | ----------- |
| X-ACCESS-TOKEN | An API access token used for authentication, provided by GetYourGuide. |
| Accept | The media type which are acceptable for the response. Set to `application/json` |



**Because the API is stateless, each API GET request should at least include the following two query parameters:**

| URL Query Parameter | Explanation                                        |
|---------------------|----------------------------------------------------|
| currency            | ISO 4217. The currency in which prices are returned. |
| cnt_language        | ISO 639. The language in which text content is returned. |

## Supported currencies to display content in:

| Currency Code _(currency)_ | Currency Name          | Symbol |
|---------------|------------------------|--------|
| AED           | United Arab Emirates Dirham | د.إ    |
| ARS           | Argentine Peso         | $      |
| AUD           | Australian Dollar      | $      |
| BGN           | Bulgarian Lev          | лв     |
| CAD           | Canadian Dollar        | $      |
| CHF           | Swiss Franc            | CHF    |
| CLP           | Chilean Peso           | $      |
| CNY           | Chinese Yuan           | ¥      |
| COP           | Colombian Peso         | $      |
| CZK           | Czech Koruna           | Kč     |
| DKK           | Danish Krone           | kr     |
| EGP           | Egyptian Pound         | £      |
| EUR           | Euro                   | €      |
| GBP           | British Pound Sterling | £      |
| HKD           | Hong Kong Dollar       | $      |
| HRK           | Croatian Kuna          | kn     |
| HUF           | Hungarian Forint       | Ft     |
| IDR           | Indonesian Rupiah      | Rp     |
| ILS           | Israeli New Shekel     | ₪      |
| INR           | Indian Rupee           | ₹      |
| JPY           | Japanese Yen           | ¥      |
| KRW           | South Korean Won       | ₩      |
| MAD           | Moroccan Dirham        | د.م.   |
| MXN           | Mexican Peso           | $      |
| MYR           | Malaysian Ringgit      | RM     |
| NOK           | Norwegian Krone        | kr     |
| NZD           | New Zealand Dollar     | $      |
| PHP           | Philippine Peso        | ₱      |
| PLN           | Polish Zloty           | zł     |
| RON           | Romanian Leu           | lei    |
| RUB           | Russian Ruble          | ₽      |
| SEK           | Swedish Krona          | kr     |
| SGD           | Singapore Dollar       | $      |
| THB           | Thai Baht              | ฿      |
| TRY           | Turkish Lira           | ₺      |
| UAH           | Ukrainian Hryvnia      | ₴      |
| USD           | United States Dollar   | $      |
| UYU           | Uruguayan Peso         | $      |
| VND           | Vietnamese Dong        | ₫      |
| ZAR           | South African Rand     | R      |

## Supported currencies to pay (checkout) in:

| Currency Code _(currency)_ | Currency Name          | Symbol |
|---------------|------------------------|--------|
| AED           | United Arab Emirates Dirham | د.إ    |
| AUD           | Australian Dollar      | $      |
| CAD           | Canadian Dollar        | $      |
| CHF           | Swiss Franc            | CHF    |
| EUR           | Euro                   | €      |
| GBP           | British Pound Sterling | £      |
| NZD           | New Zealand Dollar     | $      |
| PLN           | Polish Zloty           | zł     |
| SEK           | Swedish Krona          | kr     |
| USD           | United States Dollar   | $      |


## Available languages:

Pass the language code as `cnt_language`. The locale is the content locale that code resolves to.

| Language Code _(cnt_language)_ | Corresponding Locale Code |
| ------------- | ----------- |
| ar | ar-SA |
| ca | ca-ES |
| cs | cs-CZ |
| da | da-DK |
| de | de-DE |
| el | el-GR |
| en | en-US |
| es | es-ES |
| et | et-EE |
| fi | fi-FI |
| fr | fr-FR |
| he | he-IL |
| hr | hr-HR |
| hu | hu-HU |
| id | id-ID |
| it | it-IT |
| ja | ja-JP |
| ko | ko-KR |
| lt | lt-LT |
| lv | lv-LV |
| ms | ms-MY |
| nl | nl-NL |
| no | no-NO |
| pl | pl-PL |
| pt | pt-BR |
| ro | ro-RO |
| ru | ru-RU |
| sk | sk-SK |
| sv | sv-SE |
| th | th-TH |
| tr | tr-TR |
| zh | zh-CN |
| zh-hant | zh-TW |


**Using curl, a valid GET request is:**

`curl -H "Accept: application/json" -H "X-ACCESS-TOKEN: [YOUR TOKEN]" -X GET "https://api.getyourguide.com/1/tours/62484?cnt_language=en&currency=USD"`

## Request Limitation
The default rate limit is 130 calls per minute. Calls over the limit get a `429` response. Calls go through again as soon as the rate drops back under the limit. GetYourGuide also monitors API traffic and warns about excessive usage in relation to bookings being made. We encourage to access the API in real-time; please do not scrape the API in an attempt to cache its output.