# TL;DR

For creating (POST) a booking, you need to fetch the following information for the request body:

- **option_id**: query from `/tours/[tourId]/options`
- **start_time**: query from `/options/[optionId]/availabilities`
- **retail_price and pricing categories**: query from `/options/[optionId]/pricings`

Then use the above information to write the body of the POST request @ **/bookings**.

# Step by step

In this guide we will go through the whole booking flow for an imaginary customer. Even though the tutorial will be going into the details, it is not possible to reflect all the possibilities the API provides in it. Please use the [API specs](https://code.getyourguide.com/partner-api-spec/) for further reading.

## Finding an activity

First of all, let's find an activity our imaginary customer would like to book. There are multiple ways to achieve this, but we will focus on the most basic way here, using the `q` parameter of the [**/tours**](https://code.getyourguide.com/partner-api-spec/#/Tours/ToursQuery) endpoint. In this example, we would like to find an activity in Paris. We know our customer speaks English and wants to pay in Euro. Furthermore we want to look for tours in a specific date range **December 25, 2021 - December 30, 2021** and only display tours with a minimum rating of 4.

With the information above we can now assemble our request URL:
* `https://api.getyourguide.com/1/tours?q=Paris&date[]=2021-12-25T00:00:00&date[]=2021-12-30T23:59:59&ratig[]=4&cnt_language=en&currency=eur`

The API will return something like this (added the limit parameter, so the tour array returned is not getting to long):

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

## Option 1 - Booking and checkout via the GetYourGuide marketplace

For **Option 1** we are basically done. We just redirect the customer to the URL that is provide in the `url` field of the API response, i.e.:

* `https://www.getyourguide.com/paris-l16/paris-catacombs-skip-the-line-ticket-t66985/?partner_id=AABBCCDD&psrc=partner_api&currency=EUR`

This URL links to the activity detail page on the GetYourGuide marketplace. It is automatically populated with your `partner_id` and the booking will be attributed to your account, so you will receive your commission. Pretty easy, right?

## Option 2 - Booking and checkout via the API

While **Option 1** was easy, it was also pretty boring. So let us now look on the more advanced approach of **Option 2**. Even though we have the `tour_id` of the activity our customer, we are not even close to having the information we need to place an actual booking (adding it to a cart). We first have to understand that it not possible to book tours via the API, but only tour options. Think of tours as a "generic" products, and of tour options as the discrete products we can book. In that regard the actual availability and pricing information is bound to individual tour options. Knowing that we now have to look up the available tour options for our `tour_id`. For that we hit the corresponding [**/tours/{tours_id}/options**](/tours/{tour_id}/options) endpoint, like so:

* `https://www.getyourguide.com/1/tours/66985/options&cnt_language=en&currency=eur`

The response will look like this:
```json
{
    "_metadata": {
        // ...
    },
    "data": {
        "tour_options": [
            {
                "option_id": 265866,
                "tour_id": 66985,
                "title": "Paris: Catacombs Skip-the-Cash-Desk Ticket with Audio Guide",
                "description": "Tickets for under 18s must be bought on site.",
                "meeting_point": "Please go directly with your voucher to the entrance of the catacombs.",
                "duration": 1,
                "duration_unit": "hour",
                "cond_language": {
                    "language_audio": [
                        "es",
                        "en",
                        "fr",
                        "de"
                    ],
                    "language_booklet": [],
                    "language_live": []
                },
                "booking_parameter": [
                    {
                        "name": "language",
                        "mandatory": true
                    }
                ],
                "services": {
                    "prt": false,
                    "stl": true,
                    "wlc": false
                },
                "coordinate_type": "exact",
                "coordinates": {
                    "lat": 48.83383930000001,
                    "long": 2.3321611000000075
                },
                "price": {
                    "values": {
                        "amount": 29
                    },
                    "description": "individual"
                },
                "free_sale": true
            }
        ]
    }
}
```

### Booking parameters

This particular product only has one tour option, so we will just pick this one. With this `option_id` we can now fetch the availabilities and pricings from the corresponding endpoints. However, there is one more step we have to consider before. Notice the object `booking_parameter` which is part of the tour option:

```json
"booking_parameter": [
    {
        "name": "language",
        "mandatory": true
    }
]
```

This object defines additional information which needs to be passed in the `POST @ /bookings` request. We can see that for this tour option we need to pick a language. The available languages can be found in the object `cond_language`:

```json
"cond_language": {
    "language_audio": [
        "es",
        "en",
        "fr",
        "de"
    ],
    "language_booklet": [],
    "language_live": []
}
```

So for this tour option there are audio guides in multiple languages available. We will see how to pass this information later in the [**Posting a booking**](#posting-a-booking) section of this guide.

### Selecting the time slot and price

Before we can fetch the retail price, we need to know the exact time slot the customer wants. This is because prices are bound to the individual time slots of a given `option_id`. Please understand that all other prices, such as the one from the **/tours** endpoint, are not the final retail price and should be displayed as "from XX.YY EUR". To fetch the availabilities we call the [**/options/{option_id}/availabilities**](https://code.getyourguide.com/partner-api-spec/#/Options/OptionsGetAvailabilities) endpoint:

* `https://api.getyourguide.com/1/options/265866/availabilities?cnt_language=en&currency=eur&date[]=2021-12-25T00:00:00&date[]=2021-12-30T23:59:59`

And get this response:
```json
{
    "_metadata": {
        // ...
    },
    "data": {
        "availabilities": [
            {
                "start_time": "2021-12-26T11:00:00",
                "pricing_id": 400677,
                "vacancies": 99,
                "discount": 20
            },
            {
                "start_time": "2021-12-26T14:00:00",
                "pricing_id": 400677,
                "vacancies": 99
            },
            // ...
        ]
    }
}
```
Our customer chooses the first time slot at `2021-12-26T11:00:00`, since there is a discount of 20% associated with it. We will need to save the `start_time`, `pricing_id` and `discount` for later. Now we can find out the final retail price for the booking. For this we send a request to the [**/options/{option_id}/pricings**](https://code.getyourguide.com/partner-api-spec/#/Options/OptionsGetPricing) endpoint:

* `https://api.getyourguide.com/1/options/265866/pricings?cnt_language=en&currency=eur`


```json
{
    "_metadata": {
        // ...
    },
    "data": {
        "pricing": [
            {
                "pricing_id": 400677,
                "total_minimum_participants": 1,
                "total_maximum_participants": 9,
                "categories": [
                    {
                        "id": 781254,
                        "name": "Adults",
                        "min_age": 18,
                        "stand_alone": true,
                        "addon": false,
                        "scale": [
                            {
                                "min_participants": 1,
                                "max_participants": 100,
                                "retail_price": 29,
                                "net_price": 27.55,
                                "type": "pax"
                            }
                        ]
                    }
                ]
            }
        ]
    }
}
```

As a response we get the pricing objects for this tour option. There is the possibility for multiple pricing objects in a single tour option, notice that `pricing[]` is an array. This is why you need the `pricing_id` from the **/options/{option_id}/availabilities** endpoint, to select the correct one for the given time slot. Within a single pricing object we have we have different pricing categories. Pricing categories are basically PAX types (e.g. Adults, Children, Seniors ...). In this case we only have one option, Adults for a `retail_price` of 29 €. The `retail_price` and `net_price` are related like so:

$$
\begin{align*}
  net\_price = retail\_price \cdot \frac{100 - your\_commission\_rate}{100}
\end{align*}
$$

Now we are almost ready to place our first booking into a cart. We only need to note down the pricing `category_id` `781254` and calculate the discounted price (yes, we really have to do that ... ):

$$
\begin{align*}
  price = retail\_price \cdot \frac{100 - discount}{100}
\end{align*}
$$
$$
\begin{align*}
  \Rightarrow price = 29 \cdot \frac{100 - 20}{100} = 28.20~€
\end{align*}
$$

### Posting a booking

We now have all necessary information to POST a booking. As a reminder we got the following pieces of information:

|Field|Value|Origin|
|:---|:---|:---|
|option_id|265866|/tours/{tour_id}/options|
|start_time|2021-12-26T11:00:00|/options/{option_id}/availabilities|
|category_id|781254|/options/{option_id}/pricings|
|price|28.20|/options/{option_id}/pricings|

Additionally we need to pass the `booking_parameter` `"language"` to the booking. Note that `value_1` is the name of the array in the `cond_language` object and `value_2` is the actual language. All other possible booking parameters only require `value_1` to contain the required information. 

With this information we can assemble our request body for the POST request:

* `https://api.getyourguide.com/1/bookings`

```json
{
    "base_data": {
        "cnt_language": "en",
        "currency": "eur"
    },
    "data": {
        "booking": {
            "bookable": {
                "option_id": 265866,
                "datetime": "2021-12-26T11:00:00",
                "price": 28.20,
                "categories": [
                    {
                        "category_id": 781254,
                        "number_of_participants": 1
                    }
                ],
                "booking_parameters": [
                    {
                        "name": "language",
                        "value_1": "language_audio",
                        "value_2": "en"
                    }
                ]
            }
        }
    }
}
```

For a successful booking we get the following response:

```json
{
    "_metadata": {
        // ...
    },
    "data": {
        "bookings": {
            "shopping_cart_id": 329056148,
            "shopping_cart_hash": "XD93MUY6LTAJKUZHI2F9KHYYWS40T4MT",
            "booking_id": 170250302,
            "booking_hash": "7N1WE8IQU3PI4QJXH1LLSMCDAMJ4QS2GF",
            "status": "temp",
            "return_code": 0
        }
    }
}
```

In case anything does not work out (e.g. the price is not calculated correctly), you will receive an error response detailing which field contains invalid information.

### Some final remarks

In your first booking of a session a new cart gets created for a new booking. You can add more bookings to the same cart by passing the the `shopping_cart_id` in the POST @ /bookings request, as part of the `booking` object.

You may pass the additional string parameter `external_reference_id` as part of the bookable object. This string will be attached to the booking and is available in your analytics. A use case for this field would be to pass your internal booking reference number.

The checkout of the cart is, aside from the credit card encryption, very straight forward and will therefore not be discussed in a separate guide.