# Taxonomy

For simplicity the portal uses the [GBIF Backbone Taxonomy](https://www.gbif.org/dataset/d7dddbf4-2cf0-4f39-9b2a-bb099caae36c).
This contains all of the species hierarchy and naming information.

## Matching species

Because we use the GBIF backbone, we also rely on their species mathching for data sourced fron them.
In case of issues with occurrences not matching correctly, first make sure if it is using the same species on GBIF.
If so, the only way to resolve the mismatch is to flag the issue with GBIF and try to come up with a solution there.

For all data not coming from GBIF (e.g. the higher resolution sensitive data) we have to perform the matching ourselves.
This can lead to mistakes.

### Debugging Species matching

Our matching use the "namematching service".
The endpoint used by our data processing pipeline can be [queried manually using the API](https://namematching.natuurdata.inbo.be/swagger#/Taxonomy%20search/match).
This can be useful to determine which piece of information is actually causing the mismatch.

You can create a github issue or flag the occurrence in the portal if you believe you found a problem.

### Generating the namematching index

In order to prepare the GBIF Taxonomy for use by the namematching service we use [the gbif-taxonomy-for-la project](https://github.com/living-atlases/gbif-taxonomy-for-la).
To generate the index, we run this command:

```
./gbif-taxonomy-for-la-docker --backbone --filter_lang=nl <taxonomy-version>
```

This downloads the latest version and removes all venacular info except for Dutch.
(Needed because otherwise the regions module would show species names in random languages)

The actual namematching logic currently uses [the standard ALA code](https://github.com/AtlasOfLivingAustralia/ala-name-matching).
