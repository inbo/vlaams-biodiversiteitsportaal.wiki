# Species groups

Species groups (e.g. *Birds*, *Mammals*, *MacroInvertebrates*) and subgroups (e.g. *Bandicoots, Bilbies*) are used throughout the portal:

- the `species_group` / `species_subgroup` facets, charts and the advanced search dropdown in the biocache hub
- the "lifeform" select in the spatial portal
- the `speciesGroup` facet in the species pages (bie)

## Where the groups are defined

There is a **single source** for all services:

| File | Purpose |
|------|---------|
| `config/common/groups.json` | The species groups |
| `config/common/subgroups.json` | The species subgroups |

`config/common` is delivered to every service at `/config/common` (by the `config-init` container on AWS, by a volume mount in `docker/docker-compose.yaml` locally).

| Service | How it uses the groups | Configured in |
|---------|------------------------|---------------|
| namematching-service | Tags every name match with the groups/subgroups the taxon belongs to. The data pipelines store these on each occurrence (`speciesGroup`/`speciesSubgroup` in the biocache index). | `config/namematching-service/config.yml` (`search.groups` / `search.subgroups`) |
| biocache-service | Lists the groups for the explore / group endpoints used by the hubs. | `config/biocache-service/biocache-service.yml` (`species.groups.url` / `species.subgroups.url`) |
| bie-index | Tags taxa in the species index with a group and subgroup. | `config/bie-index/bie-index.yml` (`species.groups.location`) |

### bie-index uses a generated file

bie-index expects a different format, so `config/bie-index/groups.json` is **generated** from `config/common/groups.json`. Never edit it by hand.

```bash
scripts/generate-bie-groups.sh          # regenerate after changing config/common/groups.json
scripts/generate-bie-groups.sh --check  # verify it is up to date (also runs in the release workflow)
```

The release workflow fails if the generated file is out of date.

## Format of `groups.json`

```json
{
  "name": "Reptiles",
  "rank": "classs",
  "included": ["Testudines", "Crocodylia", "Sphenodontia", "Squamata"],
  "excluded": [],
  "parent": "Animals",
  "bieCommonNames": {
    "Testudines": "Tortoises, Turtles, Terrapins",
    "Squamata": "Lizards, Snakes"
  }
}
```

- `name`: the group name. This is the value stored on occurrences and used as translation key in the hubs.
- `rank`: rank of the `included` names. Note the ALA spelling `classs` for class.
- `included`: taxa belonging to the group, including all their descendants.
- `excluded`: taxa to exclude from the group, including their descendants (e.g. *Dicots* excludes *Liliopsida*). Not supported by bie-index.
- `parent`: optional parent group.
- `bieCommonNames`: optional, only used by bie-index. It maps an included taxon to the label bie-index uses as its subgroup. Taxa without an entry get the group name. namematching-service and biocache-service ignore this field.

## Changing groups

1. Edit `config/common/groups.json` and/or `config/common/subgroups.json`.
2. Run `scripts/generate-bie-groups.sh` and commit both files.
3. On merge to `main` the release workflow creates new config versions for all components (anything under `config/common` counts as a change for every component). Update `versions.json` in the terraform repository to deploy them.
4. Existing data is **not** updated automatically:
   - occurrences keep their old groups until they are reprocessed by the data pipelines
   - species pages keep their old groups until the next bie-index import

## Pitfalls

- Every name in `included` / `excluded` is looked up in the taxonomy when namematching-service starts.
  With a new backbone some names can become ambiguous. For example, in the Catalogue of Life based backbone *Chironomidae* and *Muscidae* exist both as accepted families and as synonyms of their own type tribes (*Chironomini*, *Muscini*).
  Our namematching-service fork resolves this to the accepted (parent) taxon and logs a warning (`Species group name ... parent is a synonym of child`).
  Check the startup logs for these warnings after switching backbones, see [[Taxonomy]].
- Group names are case-sensitive and must match the translation keys in the hubs (e.g. `config/biocache-hub/i18n`).
