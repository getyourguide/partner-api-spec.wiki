## TL;DR
For creating a booking, you need the following information:

- **option_id**: query from `/tours/[tourId]/options`
- **start_time**: query from `/options/[optionId]/availabilities`
- **retail_price and pricing categories**: query from `/options/[optionId]/pricings`

Then use the above information to write the body of the request.

## Step by step
First of all, let's find a product we would like to book. There are multiple ways to achieve this, but we will focus on the most basic way here, using the `q` parameter of the [**/tours**](https://code.getyourguide.com/partner-api-spec/#/Tours/ToursQuery) endpoint. In this example, we would like to find an activity in Paris. Furthermore we want to look for tours in a specific date range `December 25, 2021 - December 30, 2021` and only display tours with a minimum rating of 4.