All of the platforms functionality is available through a REST-API.
Documentation is made available through Swagger/OpenAPI.

## Galah

In addition to the REST-API, there are client packages available for [R](https://github.com/AtlasOfLivingAustralia/galah-R) and [Python](https://github.com/AtlasOfLivingAustralia/galah-Python).

We are currently working on making sure authentication is also supported:  
<https://github.com/inbo/vlaams-biodiversiteitsportaal/issues/1004>

## Rest

- Occurrences: <https://natuurdata.inbo.be/biocache-service/>
- Species: <https://natuurdata.inbo.be/bie-index/openapi>
- Species-lists: <https://natuurdata.inbo.be/species-list/openapi>
- Namematching Service: <https://namematching.natuurdata.inbo.be/swagger>
- Datasets: <https://natuurdata.inbo.be/collectory/openapi>
- Spatial layers: <https://natuurdata.inbo.be/spatial-service/openapi>
- Alerts: <https://natuurdata.inbo.be/alerts/openapi>
- Data Quality Filter Service: <https://natuurdata.inbo.be/data-quality-filter-service/openapi>

## Authentication

Authentication is provided using Keycloak and OpenID-Connect.
The access token should be provided in the http header together with the request.
