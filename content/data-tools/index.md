{
  "title": "Data & tools",
  "type": "docs",
  "wordpress_id": 94,
  "lastmod": "2018-04-12T03:36:58Z",
  "toc_hide": false,
  "linkTitle": "Data & tools",
  "weight": 20,
  "aliases": [
    "/environmental-information/"
  ]
}

SKOPE is initially focusing on providing high spatial resolution precipitation and temperature data for the last 2000 years in the Southwest US.

A key project effort is [PaleoCAR]({{< relref "/paleocar" >}} "Paleoenvironmental Reconstruction (PaleoCAR)").  PaleoCAR implements a a correlation adjusted regression of tree ring series with 100+ years of contemporary data modeled by PRISM at an 800 m scale to retrodict climatic variables, notably precipitation and temperature over the last 2000 years.

<a title="FedData" href='{{< relref "/feddata" >}}'><em>FedData</em></a> is a package for the <em>R</em> statistical environment that allows for automated access to several federated data sources. The package is under active development by SKOPE researchers.

<a title="Risk Landscapes" href='{{< relref "/risk-landscapes" >}}'>Risk Landscapes</a> use high spatial resolution temperature and precipitation data (both historic and prehistoric--from PaleoCAR) to assess the spatial distribution, through time of the local risk of crop failure from runoff and dry farming technologies.

## Python notebook examples

Use the SKOPE API to compare reconstructed precipitation near Chaco before, during, and after the twelfth-century drought. Export the annual values, request parameters, and dataset release details to CSV.

- [Jupyter notebook](https://github.com/openskope/skope-api/blob/main/docs/notebooks/chaco-extraction.ipynb)
- [Marimo demo](https://github.com/openskope/skope-api/blob/main/docs/notebooks/chaco_marimo.py)

[Set up and run either notebook](https://github.com/openskope/skope-api/blob/main/docs/notebooks/README.md).

## More environmental data resources

[Browse web-accessible environmental data and climate reconstruction resources]({{< relref "/environmental-data-resources" >}}).

## Data methods

- [Provenance]({{< relref "/provenance" >}})
- [Data integration]({{< relref "/data-integration" >}})
- [YesWorkflow]({{< relref "/yesworkflow" >}})
