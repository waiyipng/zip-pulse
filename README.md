# ZIP Pulse

Single-file web page showing live public info for a place: local time and daylight, weather (7-day with icons), alerts, traffic cameras (6 nearest, on a numbered map), news, crime and safety headlines, live streams, traffic map, radar, air quality, earthquakes and local facts. No build, no API keys.

**Countries:** United States, Australia, New Zealand, Canada, Singapore, Hong Kong, Finland. Enter a zip / postcode or a full address (with autocomplete), or use "My location".

Run locally: `python3 -m http.server 8000` then open http://localhost:8000/ (e.g. `#94103` for a US zip).

Camera sources: NYC DOT and Caltrans (US), QLDTraffic (Queensland), NZTA, DriveBC (Canada), LTA / data.gov.sg (Singapore), HK Transport Department, Digitraffic (Finland). Optional free keys (Windy, TomTom) extend coverage. The `cameras-*.json` files are snapshots of camera lists whose APIs cannot be called directly from a browser; images load live from the source.
