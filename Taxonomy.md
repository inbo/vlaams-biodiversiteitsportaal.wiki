# Taxonomy

For simplicity the portal uses the [Catalog of life](https://www.gbif.org/dataset/7ddf754f-d193-4cc9-b351-99906754a03b).  
This is the same backbone used by GBIF.
It contains all of the species hierarchy and naming information used by the portal.

## Matching species

Because we use the same backbone as GBIF, we also rely on their species matching for all the data we source from them (which is almost everything).
In case of issues with occurrences not matching correctly, first make sure if it is using the same species on GBIF.
If so, the only way to resolve the mismatch is to flag the issue with GBIF and try to come up with a solution there.

For all data not coming from GBIF (e.g. the higher resolution sensitive data) we have to perform the matching ourselves.
This can lead to mistakes.
In that case contact us directly to see if we can resolve the issue.

### Debugging Species matching

Our matching use the "namematching service".
The endpoint used by our data processing pipeline can be [queried manually using the API](https://namematching.natuurdata.inbo.be/swagger#/Taxonomy%20search/match).
This can be useful to determine which piece of information is actually causing the mismatch.

You can create a github issue or flag the occurrence in the portal if you believe you found a problem.

### Generating the namematching index

In order to prepare the taxonomy for use by the namematching service we use [the gbif-taxonomy-for-la project](https://github.com/living-atlases/gbif-taxonomy-for-la).
To generate the index, we run this command:

```
./gbif-taxonomy-for-la-docker --backbone --filter_lang=nl --name-authors --dwca --namematching-index 2026-11-09
```

This downloads the latest version and removes all venacular info except for Dutch.
(Needed because otherwise the regions module would show species names in random languages)

The actual namematching logic currently uses [the standard ALA code](https://github.com/AtlasOfLivingAustralia/ala-name-matching).

After switching to a new backbone, check the namematching-service startup logs for species group warnings, see [[Species groups]].
