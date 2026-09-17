# Prez - the IDN's catalogue platform

The [IDN's Indigenous Data Catalogue](https://data.idnau.org) is an instance of Prez (v4, [UI](https://github.com/RDFLib/prez-ui), [API](https://github.com/RDFLib/prez)) - a Linked Data API platform for displaying catalogues in RDF.

## How to use

The home & search pages contain the search portal, where you can search for any record in the catalogue.

You can also browse through the catalogue's hierarchy by clicking "Catalogues" at the top.

Some pages allow you to select different views of the data, surfacing different properties to render about a record. Under "Alternate Views & Formats" at the top of the page, you can select a profile to display from the dropdown. You can also download the source RDF for that profile.

## Configuration

The repository for the IDN's Prez UI theme and API config can be found here - https://github.com/idn-au/idn-prez4

### UI Customisation

See the [Prez UI theming documentation](https://github.com/RDFLib/prez-ui/blob/main/docs/theming.md) for more info.

Changes to the UI theme will trigger a workflow to push changes to the live catalogue.

### API config
The IDN Prez API configuration is mostly located in the Docker Compose file `prez-compose.yaml` as environment variables. See the [Prez documentation](https://github.com/RDFLib/prez#configuration) for more info.

Changes to the API config will trigger a workflow to push changes to the live catalogue (coming soon).

#### Profiles
The profiles available in the IDN Prez instance are defined in `prez-profiles.trig`.

This includes facet profiles.

See the Prez documentation on profiles - https://github.com/RDFLib/prez/blob/main/docs/development.md#profiles

#### Endpoints
The endpoints available in the IDN Prez instance are defined in `prez-endpoints.trig`.

See the Prez documentation on endpoints - https://github.com/RDFLib/prez/blob/main/docs/custom_endpoints.md

#### Prefixes (coming soon)

## Running Prez Locally
The process below should help you get started with running & testing the Prez stack locally. This isn't a comprehensive guide - only a starting point - and will include better scripts and/or a local testing environment template in the future.

> [!NOTE]
> Some variables will need to be modified for local use (e.g. username/password, URLs [eg localhost], etc)

1. Clone & install (`uv sync`) the catalogue repo from https://github.com/idn-au/indigenous-data-catalogue
2. Create a `docker/` folder in this project and create `fuseki/` & `rdf/` folders inside it
3. Copy the files from the fuseki folder in the infrastructure repo into the `docker/` folder - https://github.com/idn-au/idn-infrastructure/tree/main/fuseki
4. Create a file in the `docker/` folder called `spatial_tdb.sh` with the following content:
```bash
docker run \
    -v ./fuseki:/fuseki \
    -v ./rdf:/rdf \
    -v "./prez-config.ttl:/config.ttl" \
    -v "./fuseki/databases:/fuseki/databases" \
    -e DATASET=/fuseki/databases/prez4 \
    -e SPATIAL=true \
    -e TEXT=true \
    --rm \
    ghcr.io/kurrawong/tdb2-generation:master 
```
5. Create a file in the project's root called `load.sh` with the following content:
```bash
kgm validate manifest.ttl
kgm sync -u $USERNAME -p $PASSWORD manifest.ttl http://localhost:3030/prez4 True False True False
uv run python scripts/sync_labels.py
uv run python scripts/sync_agents.py
uv run python scripts/clear_spatial.py
rm docker/rdf/*
cp resources/reference/datasets/features/* docker/rdf/
cd docker/
docker compose -f fuseki-compose.yaml stop
sh spatial_tdb.sh
docker compose -f fuseki-compose.yaml up -d
```
6. Run `load.sh`
7. Clone & install (`pnpm install`) the UI repo adjacent to the above repo - https://github.com/idn-au/idn-prez4
8. Load the [endpoints](https://github.com/idn-au/idn-prez4/blob/main/prez-endpoints.trig) & [profiles](https://github.com/idn-au/idn-prez4/blob/main/prez-profiles.trig) config from the UI repo by loading the TriG files directly into Fuseki (a script will be provided soon to repeat this process)
9. Run Prez API in Docker compose using the compose file from the UI repo - https://github.com/idn-au/idn-prez4/blob/main/prez-compose.yaml
10. Run the UI instance (`pnpm dev`) pointing to the Prez API URL (http://localhost:8000)

> [!NOTE]
> Each time the data is re-loaded or the Prez config is updated, the Prez container needs to be restarted
