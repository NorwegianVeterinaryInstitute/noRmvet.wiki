You can filter the data manually or with the function `filter_nv_data()`, which takes the output from the `create_mic_and_phenotype()` function as input data.

### Usage:
```
filter_nv_data(
  data,
  bacteria_category = NULL,
  material_group = NULL,
  bacteria_group = NULL,
  species_group = NULL,
  reporting_year = NULL,
  keep_all = NULL
)
```

### Arguments:

```
data               The data holding the MIC values and sample information
bacteria_category  Bacterial category to filter on
material_group     Material group to filter on, leave blank for summarising across material groups
bacteria_group     Bacteria group to filter on
species_group      Animal species to filter on, leave blank to include all species
reporting_year     Report year to filter on
keep_all           Set to TRUE if you want to keep all columns after filtering (default: false)
```

### Examples:
Filter data on indicator *Enterococcus faecium* for broilers in caecal samples from 2020:
```
filter_nv_data(
  cleandata,
  bacteria_category = "Indikator",
  bacteria_group = "Enterococcus faecium",
  material_group = "Tarminnhold",
  species_group = "Høns",
  reporting_year = "2020"
)
```

Filter data on indicator *E. coli* from all species and on any material group in 2018 and 2020:
```
filter_nv_data(
  cleandata,
  bacteria_category = "Indikator",
  bacteria_group = "Escherichia coli",
  reporting_year = c("2018","2020")
)
```