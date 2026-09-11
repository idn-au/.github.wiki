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

#### Endpoints
The endpoints available in the IDN Prez instance are defined in `prez-endpoints.trig`.

#### Prefixes (coming soon)
