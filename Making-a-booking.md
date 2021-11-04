## TL;DR
For creating a booking, you need the following information:

- **option_id**: query from `/tours/[tourId]/options`
- **start_time**: query from `/options/[optionId]/availabilities`
- **retail_price and pricing categories**: query from `/options/[optionId]/pricings`

Then use the above information to write the body of the request.

## Step by step

### Finding an activity

First of all, let's find an activity we would like to book. There are multiple ways to achieve this, but we will focus on the most basic way here, using the `q` parameter of the [**/tours**](https://code.getyourguide.com/partner-api-spec/#/Tours/ToursQuery) endpoint. In this example, we would like to find an activity in Paris. Furthermore we want to look for tours in a specific date range `December 25, 2021 - December 30, 2021` and only display tours with a minimum rating of 4.

With the information above we can now assemble our request URL:
`https://api.getyourguide.com/1/tours?q=Paris&date[]=2021-12-25T00:00:00&date[]=2021-12-30T23:59:59&ratig[]=4`