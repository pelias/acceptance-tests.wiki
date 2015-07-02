#### Test one thing at a time

It's tempting to make a 'super' test which covers many different features.

Unfortunately this can lead to brittle tests, as the case will fail on multiple conditions; making debugging and subsequent re-factoring a pain.

Ask yourself "what am I testing here?" and focus on asserting that single behaviour, try to avoid testing as much of the rest of the system as you possibly can.

Creating separate tests for other features allows you file them in the correct directory and group and run similar cases easily.

Remember to focus on the *quality*, *succinctness* and *strength* of the test not the *quantity* of assertions it makes, tests should be flexible enough to continue passing as unrelated changes are made to the system, and allow us to avoid repetitive re-factoring just to keep them passing.

The case below is a good example of this, it is **very** strict in that the query must return these exact 2 records in the top 2 results. If a change is made to *any* of the properties the test will fail.

We can actually change it to be *even more* strict while making the test less brittle. I am assuming that we are testing that "yankee stadium in the bronx should be the top result for the query 'yankee stadium'"

```javascript
// bad
"in": {
  "input": "yankee stadium"
},
"expected": {
  "properties": [
    {
      "layer": "osmway",
      "name": "Yankee Stadium",
      "alpha3": "USA",
      "admin0": "United States",
      "admin1": "New York",
      "admin1_abbr": "NY",
      "admin2": "Bronx County",
      "local_admin": "Bronx",
      "locality": "New York",
      "neighborhood": "West Concourse",
      "text": "Yankee Stadium, Bronx, NY"
    },
    {
      "layer": "geoname",
      "name": "Yankee Stadium",
      "alpha3": "USA",
      "admin0": "United States",
      "admin1": "New York",
      "admin2": "Bronx",
      "text": "Yankee Stadium, Bronx, NY",
      "admin1_abbr": "NY"
    }
  ],
  "priorityThresh": 2
}

// good
"in": {
  "input": "yankee stadium"
},
"expected": {
  "properties": [ { "text": "Yankee Stadium, Bronx, NY" } ],
  "priorityThresh": 1
},
```

---

#### Avoid ambiguous place names



bad:
```javascript
"endpoint": "search/coarse",
"in": {
  "lat": 40.744243,
  "lon": -73.990342,
  "input": "new york"
},
"unexpected": {
  "properties": [
    {
      "name": "New York City",
      "alpha3": "USA",
      "admin0": "United States",
      "admin1": "New York",
      "admin1_abbr": "NY",
      "admin2": "New York County",
      "local_admin": "Manhattan",
      "locality": "New York",
      "text": "New York City, Manhattan, NY"
    }
  ]
}
```

---

#### Don't assume all users are in the same geography as you


---


Things to avoid:

#### copy->paste the 'actual' to the 'expected'