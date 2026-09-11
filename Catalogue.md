# The Indigenous Data Catalogue

The IDN's Indigenous Data Catalogue is online here - https://data.idnau.org

> [!NOTE]
> On how to use & configure the catalogue website, see the [Prez](Prez.md) page.

## Updating the catalogue
The catalogue data is managed in the [indigenous-data-catalogue](https://github.com/idn-au/indigenous-data-catalogue) repo on GitHub.

> [!NOTE]
> See the [Metadata](Metadata.md) page on how to write metadata records for the catalogue.

Resources go in the `resources/` folder. In this folder, resources have been split into categories representing their purpose:

- `agents/`
- `demo/`
- `external/`
- `isu/`
- `keeping-place/`
- `reference/`

When adding a resource to one of these folders (except for agents), ensure that it is tagged with that corresponding category using `schema:keywords`, e.g.:

```turtle
<https://example.com/myresource>
    ...
      schema:keywords "Reference" ;
    ...
.
```

Syncing is done using the [`kgm`](https://github.com/Kurrawong/kgm) tool, which defines a manifest and a catalogue at `manifest.ttl` & `catalogue.ttl` respectively. If the folder has a `sync/` folder, only resources within that folder are synced to the live catalogue.

When a resource is updated, ensure that the `schema:dateModified` and/or version (`owl:versionIRI`, `owl:versionInfo` or `schema:version`) is updated to ensure that resource is synced.

> [!TIP]
> Format your files using the [`kurra`](https://github.com/Kurrawong/kurra) CLI tool for consistent formatting

If a new resource will be added to the catalogue, ensure that its IRI is added to the catalogue's `schema:hasPart` in `catalogue.ttl`.

### Spatial Data
The metadata for spatial datasets & feature collections are located in `resources/reference/datasets/metadata/` as Turtle files and are synced by `kgm`. The spatial features for each feature collection are located in `resources/reference/datasets/features/` in TriG files. Due to the limit of 100MiB per file on GitHub, some features files are split into parts. See the catalogue's README for more info on how to work on these files.

## Making a change request
When requesting a change, make your changes from a branch off the `main` branch. Once ready, submit a pull request and tag the appropriate reviewer(s). Once a pull request is made or updated, a workflow will run to validate that your changes are correct and conform to any profiles used, and the manifest and catalogue are valid.

If your pull request is not ready for review, please mark the pull request as a draft pull request. Open, non-draft pull requests are treated as ready to review in a finished state.

Once approved, the pull request creator should merge and delete the branch. A workflow will then run to sync your changes to the live catalogue.
