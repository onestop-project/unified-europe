# The OneSTOP list of Introduced and Invasive Species of the European Union

## Rationale

This repository contains the functionality to create and standardize the _The OneSTOP list of Introduced and Invasive Species of the European Union_ to a [Darwin Core checklist](https://www.gbif.org/dataset-classes) that can be harvested by [GBIF](http://www.gbif.org).

This unified checklist is the result of an open and reproducible data pipeline developed for the OneSTOP project (https://www.onestop-project.eu/). In the data publication pipeline, we use the r package [elodea](https://onestop-project.github.io/elodea/) to standardize and publish a selection of authoritative species checklists as Darwin Core Archives to GBIF. Predominantly, these checklists record the presence of alien species in Europe per country and are maintained by their respective authors. In the data processing pipeline, we extract all European non-native taxa from these checklists and unify their taxonomy using the [Catalogue of Life](https://doi.org/10.48580/dgz9s). The sources used for the unified checklist of Europe are:

1. Global Register of Introduced and Invasive Species - Albania (Rakaj & Pagad 2026)
2. Global Register of Introduced and Invasive Species - Andorra (Salas Sopena et al., 2026)
3. ...

## Workflow

To be updated

## Published dataset

To update once published

## Repo structure

The repository structure is based on [Cookiecutter Data Science](http://drivendata.github.io/cookiecutter-data-science/) and the [Checklist recipe](https://github.com/trias-project/checklist-recipe). Files and directories indicated with `GENERATED` should not be edited manually.

```
├── README.md              : Description of this repository
├── LICENSE                : Repository license
├── unified-europe.Rproj : RStudio project file
├── .gitignore             : Files and directories to be ignored by git
│
├── data
│   ├── interim            : Source data as downloaded from COL with elodea GENERATED
│   ├── processd           : Unified data GENERATED
│   └── processed          : Darwin Core output of mapping script GENERATED
│
└── src
    ├── checklist.yml     
    ├── download-data.Rmd  : Script to get taxa and distributions
    ├── filter-data.Rmd    : Script to standardize taxa and distributions
    ├── unify-data.Rmd  : Script to merge all data and map to Darwin Core
```

## Contributors

[List of contributors](https://github.com/trias-project/unified-checklist/contributors)

## License

[MIT License](https://github.com/trias-project/unified-checklist/blob/master/LICENSE) for the code and documentation in this repository. The included data is released under another license.
