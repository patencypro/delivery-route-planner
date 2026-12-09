# Delivery route planner

Plan the fastest order for a list of delivery stops, with an optional start and finish point.
Address search uses OpenStreetMap (Photon), routing uses OSRM, and the finished route opens in Google Maps for navigation.

Everything runs in the browser; stops are saved only on the device you use.

## Built-in dental office list

`dental_offices.json` lists dental offices in Reno, Sparks, Carson City and Truckee, built in December 2026 from the
federal NPI Registry (practice addresses), with sign names from OpenStreetMap and map positions from the US Census
geocoder and Washoe County address points. Street addresses in Reno and Sparks are looked up live from Washoe County.

Office hours (`h`, with confidence `hq`) were collected in December 2026 from practice websites and directory
listings. Only high/medium-confidence hours steer the route; offices without reliable hours are treated as open.
