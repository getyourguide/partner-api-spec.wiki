## TL;DR
For creating (POST) a booking, you need to fetch the following information for the request body:

- **option_id**: query from `/tours/[tourId]/options`
- **start_time**: query from `/options/[optionId]/availabilities`
- **retail_price and pricing categories**: query from `/options/[optionId]/pricings`

Then use the above information to write the body of the request.

## Step by step
In this tutorial we will go through the whole booking flow for an imaginary customer. Even though the tutorial will be going into the details, it is not possible to reflect all the possibilities the API provides in it. Please use the [API specs](https://code.getyourguide.com/partner-api-spec/) for further reading.

### Finding an activity

First of all, let's find an activity our imaginary customer would like to book. There are multiple ways to achieve this, but we will focus on the most basic way here, using the `q` parameter of the [**/tours**](https://code.getyourguide.com/partner-api-spec/#/Tours/ToursQuery) endpoint. In this example, we would like to find an activity in Paris. We know our customer speaks English and wants to pay in Euro. Furthermore we want to look for tours in a specific date range `December 25, 2021 - December 30, 2021` and only display tours with a minimum rating of 4.

With the information above we can now assemble our request URL:
* `https://api.getyourguide.com/1/tours?q=Paris&date[]=2021-12-25T00:00:00&date[]=2021-12-30T23:59:59&ratig[]=4&cnt_language=en&currency=eur`

The API will return something like this (added the limit parameter, so the tour array retruned is not getting to long):
```json
{
    "_metadata": {
        "descriptor": "GetYourGuide AG",
        "method": "getTourByQueryAction",
        "date": "2021-11-04T12:21:43Z",
        "status": "OK",
        "query": "cnt_language=en&currency=eur&date%5B%5D=2021-12-25T00%3A00%3A00&date%5B%5D=2021-12-30T23%3A59%3A59&limit=2&q=Paris&ratig%5B%5D=4",
        "availableLanguages": [
            "en",
            "es",
            "fr",
            "de"
        ],
        "exchange": {
            "rate": 1,
            "currency": "eur"
        },
        "totalCount": 498,
        "limit": 10,
        "offset": 0
    },
    "data": {
        "tours": [
            // ...
            {
                "tour_id": 66985,
                "tour_code": "deprecated",
                "cond_language": [
                    "en",
                    "es",
                    "fr",
                    "de"
                ],
                "title": "Paris: Catacombs Skip-the-Cash-Desk Ticket with Audio Guide",
                "abstract": "Skip the cash desk line at the Paris Catacombs. Discover a darker side to the “City of Lights.” Descend beneath the streets of Paris and listen to commentary from your informative audio guide, available in 4 languages.",
                "bestseller": false,
                "certified": true,
                "has_pick_up": false,
                "overall_rating": 4.4974,
                "number_of_ratings": 7000,
                "pictures": [
                    {
                        "id": 1,
                        "url": "https://cdn.getyourguide.com/img/tour/59cba8cb6b06c.jpeg/[format_id].jpg",
                        "ssl_url": "https://cdn.getyourguide.com/img/tour/59cba8cb6b06c.jpeg/[format_id].jpg",
                        "verified": true
                    }
                ],
                "coordinates": {
                    "lat": 48.85693,
                    "long": 2.3412
                },
                "price": {
                    "values": {
                        "amount": 29
                    },
                    "description": "individual"
                },
                "categories": [
                    {
                        "category_id": 27,
                        "name": "Culture & History"
                    }
                ],
                "locations": [
                    {
                        "location_id": 965,
                        "type": "area",
                        "name": "Ile-de-France",
                        "english_name": "Ile-de-France",
                        "country": "FR",
                        "coordinates": {
                            "lat": 48.680809,
                            "long": 2.50261
                        }
                    }
                ],
                "url": "https://www.getyourguide.com/paris-l16/paris-catacombs-skip-the-line-ticket-t66985/?partner_id=8OXMHTJ&psrc=partner_api&currency=EUR",
                "durations": [
                    {
                        "duration": 1,
                        "unit": "hour"
                    }
                ]
            }
          // ...
        ]
    }
}
```

Let's say our imaginary customer conveniently would like to book the tour with the id `66985`. Now we have two options, depending on the type (complexity) of your integration:
1. The booking and checkout process will happen via the GetYourGuide marketplace
2. The booking and checkout process will happen via the API

### Option 1: Booking and checkout via the GetYourGuide marketplace

For **Option 1** we are basically done. We just redirect the customer to the URL that is provide in the `url` field of the API response, i.e.:

* `https://www.getyourguide.com/paris-l16/paris-catacombs-skip-the-line-ticket-t66985/?partner_id=AABBCCDD&psrc=partner_api&currency=EUR`

This URL links to the activity detail page on the GetYourGuide marketplace. It is automatically populated with your `partner_id` and the booking will be attributed to your account, so you will receive your commission. Pretty easy, right?

### Option 2: Booking and checkout via the API

While **Option 1** was easy, it was also pretty boring. So let us now look on the more advanced approach of **Option2**. Even though we have the `tour_id` of the activity our customer, we are not even close to having the information we need to place an actual booking (adding it to a cart). We first have to understand that it not possible to book tours via the API, but only **tour options**. Think of tours as a "generic" product and of tour options as the discrete products we can book. Knowing that we now have to look up the available tour options for out tour id. For that we hit the corresponding [**/tours/{tours_id}/options**](/{version}/tours/{tour_id}/options) endpoint.

...TBC