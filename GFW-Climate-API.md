The API will provide the following end points (more detail will be added as we go along).

## Countries
Get index of countries and the information for a specific country.

* GET /api/v1/countries
* GET /api/v1/countries/:id

## Indicators
Get list of existing indicators.

* GET /api/v1/indicators


## Countries' indicators
First endpoints will list the available indicators for a given country, and the second one will provide the data for a specific indicator for a given country.

* GET /api/v1/countries/:id/indicators
* GET /api/v1/countries/:id/indicators/:id