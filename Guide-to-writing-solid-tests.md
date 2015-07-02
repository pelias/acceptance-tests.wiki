
#### Test one thing at a time

It's tempting to make a 'super' test which covers many different features. This can lead to brittle tests as the case will fail on multiple conditions; making debugging and subsequent re-factoring tricky.

bad:


#### Use a complete and unambiguous name when not testing linguistics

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


Things to avoid:

#### copy->paste the 'actual' to the 'expected'
