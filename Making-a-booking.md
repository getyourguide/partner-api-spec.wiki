## TL;DR
For creating a booking, you need the following information:

- **option_id**: query from `/tours/[tourId]/options`
- **start_time**: query from `/options/[optionId]/availabilities`
- **retail_price and pricing categories**: query from `/options/[optionId]/pricings`

Then use the above information to write the body of the request.

## Step by step
