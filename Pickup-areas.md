# Pickup areas

Some options pick travelers up. The option's `pick_up_location` says where, and its `type` says how:

- `from_locations`: fixed pickup points in `locations`. The traveler picks one.
- `from_areas`: areas in `areas`. The traveler can be picked up anywhere inside one of them.

`type` can be null, and `areas` or `locations` can be missing. A location has `name`, `full_address` and `coordinates`. Each of them can be null.

Read pickup areas from `GET /tours/{tour_id}/options` or `GET /options/{option_id}`. Only these two endpoints return `geometry`. `GET /tours` and `GET /tours/{tour_id}` never do.

## Reading an area

| Field | What it is |
| --- | --- |
| `name` | Short name, e.g. "Manhattan". Can be empty. |
| `full_address` | Longer label. Can describe the whole pickup region rather than this area. Can be null. |
| `coordinates` | A reference point for the area. It is not guaranteed to be inside `geometry`. Can be null. |
| `bounding_box` | The rectangle around the area. When the pickup question is mandatory, `POST /bookings` checks the pickup point against it. Can be null; then there is no `geometry` either. |
| `geometry` | The area's shape, as a GeoJSON Polygon. |

`geometry` is GeoJSON:

- `type` is always `Polygon`.
- `coordinates` is a list of rings. The first ring is the outline. Any further rings are holes: places inside the outline that the area does not cover.
- Each ring is closed: its first and last positions are the same.
- Each position is two numbers, `[longitude, latitude]`. This is the reverse of the `lat`/`long` objects in the rest of the API.
- Supplier rings keep the direction they were drawn in, so a ring can run clockwise or counterclockwise. Tell the outline from a hole by its place in the list, not by its direction.

When the supplier did not draw a shape, `geometry` is the `bounding_box` as a rectangle. So `geometry` alone does not tell you whether the supplier drew a shape. `geometry` is absent only when there is no shape and the `bounding_box` is missing, incomplete, or has zero or negative size.

An area without holes. `geometry` has one ring, the outline:

```json
{
  "name": "Sharjah",
  "full_address": "Sharjah, United Arab Emirates",
  "coordinates": { "lat": 25.34, "long": 55.40 },
  "bounding_box": { "sw_lat": 25.32, "sw_long": 55.38, "ne_lat": 25.36, "ne_long": 55.42 },
  "geometry": {
    "type": "Polygon",
    "coordinates": [
      [[55.38, 25.32], [55.42, 25.33], [55.41, 25.36], [55.38, 25.35], [55.38, 25.32]]
    ]
  }
}
```

An area with a hole. `geometry` has two rings:

```json
"geometry": {
  "type": "Polygon",
  "coordinates": [
    [[55.30, 25.20], [55.36, 25.20], [55.36, 25.26], [55.30, 25.26], [55.30, 25.20]],
    [[55.32, 25.22], [55.32, 25.24], [55.34, 25.24], [55.34, 25.22], [55.32, 25.22]]
  ]
}
```

The first ring is the outline and the second is a hole. A point is in the area when it is inside the outline and not inside any hole.

Shapes can make these responses much larger. Send an `Accept-Encoding` header (for example `br`) to get them compressed.

## Shapes with several polygons

A supplier's shape can have several polygons. It is returned as one area per polygon:

- Each area's `geometry` is its own polygon.
- The first area keeps the original `coordinates`. Its `bounding_box` is the original area's box, so it can be larger than its `geometry`. If the original area has no box, it is the rectangle around its polygon.
- Each other area has its polygon's center as `coordinates` and the rectangle around its polygon as `bounding_box`.

To show the whole pickup zone, draw the `geometry` of every area.

## Checking a pickup point

A place is served when it is inside the outline of at least one area's `geometry`, and not inside one of that area's holes.

When the pickup question is mandatory, `POST /bookings` checks the point against `bounding_box`, not `geometry` yet. So it also accepts points outside the drawn shape, such as a point between the polygons of a split shape. This may be tightened, so check the point against `geometry` before you book: a point outside it is outside the area the supplier serves.

## Answering the pickup question

When an option picks travelers up, its `questions.booking_questions` include `booking_pick_up_location`, together with the deprecated `booking_customer_accommodation`. Both have the same `mandatory` value. Answer `booking_pick_up_location` only, with `full_address` and `coordinates`:

```json
"booking_questions": {
  "booking_pick_up_location": {
    "full_address": "Al Majaz Waterfront, Sharjah, United Arab Emirates",
    "coordinates": { "lat": 25.33, "long": 55.39 }
  }
}
```

When the question has `mandatory: true`, `POST /bookings` checks the answer:

- An answer is required. With no answer, the request fails with `400` and error code `351`.
- Answering both questions fails with `400` and error code `359`.
- `full_address` is not blank and has at most 2,000 characters. `lat` and `long` are present and in range.
- `from_areas` with `areas`: the point is inside at least one area's `bounding_box`. An area without a complete `bounding_box` matches no point.
- `from_locations` with `locations`: the point matches the `coordinates` of one of the `locations`, to within 0.00001 degrees.
- `type` is null or any other value: the point is checked as above against whichever of `areas` or `locations` is set. With both or neither set, it is not matched against either.
- No `pick_up_location`, or `type` is `from_areas` or `from_locations` without that list: the point is not matched against areas or locations.
- Every option: the point is within 1,500 km of the activity.

If one of these checks fails, the request fails with `400` and error code `351`. If the activity has no location to measure from, the request fails with `503`.

When the question has `mandatory: false`, or the option does not ask it, `POST /bookings` only checks that `coordinates` has `lat` and `long` and that they are in range. Otherwise the request fails with `400` and error code `351`.
