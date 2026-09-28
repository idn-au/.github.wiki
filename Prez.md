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
For setting up a local development environment for running Prez and (re)loading data, some scripts have been provided. Follow the process below to get started.

### Requirements
The following is required to be installed and set up on your machine before proceeding:
- [Docker](https://docs.docker.com/get-started/get-docker/)
- [uv](https://docs.astral.sh/uv/getting-started/installation/)
- [kgm](https://kurrawong.github.io/kgm/#install) (install with `uv`)
- [GitHub CLI](https://github.com/cli/cli#installation)
- [pnpm](https://pnpm.io/installation)

This process is intended to be run from the locally cloned [Indigenous Data Catalogue repo](https://github.com/idn-au/indigenous-data-catalogue). You will also need an `.env` file with the variables set in that directory.

### Setting up the environment
> [!NOTE]
> After cloning the [Indigenous Data Catalogue repo](https://github.com/idn-au/indigenous-data-catalogue), the rest of this tutorial will assume that you're in the root of that directory.

Run the initialisation script:

```bash
sh scripts/init.sh
```

Clone & install (`pnpm install`) the UI repo adjacent to the above repo - https://github.com/idn-au/idn-prez4

Run the UI instance (`pnpm dev`) pointing to the Prez API URL (http://localhost:8000)

### (Re)loading data
Run the loading script:

```bash
sh scripts/load.sh
```

> [!NOTE]
> Each time the data is re-loaded or the Prez config is updated, the Prez container needs to be restarted
