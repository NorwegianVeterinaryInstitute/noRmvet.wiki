This is a list of functions available in the noRmvet package, and a small description on what they do. For details, please refer to each function's help page in R, using `?`.

| Function name              | Description                                                |
|----------------------------|------------------------------------------------------------|
| `calculate_aggregated_res` | Calculate resistance occurrences for antimicrobial classes |
| `calculate_mdr`            | Calculate the fraction of samples resistant to one, two and/or more antimicrobial classes     |
| `calculate_res_occurrence` | Calculate occurrence of resistance per substance per group of samples |
| `calculate_res_occurrence_salmonella` | Calculate occurrence of resistance per substance per group of salmonella samples
| `count_samples` | Count the number of samples in the database, filtering on year |
| `create_mic_and_phenotype` | Function to clean and generate corrected MIC values and phenotypes from the data extracted with `fetch_nv_mic_data` |
| `create_micdist` | Generate MIC-distribution for a set of samples |
| `create_micdist_salmonella` | Generate MIC-distribution for a set of Salmonella samples |
| `fetch_nv_data` | Extract data from the database, on the sample level |
| `fetch_nv_mic_data` | Extract data from the database, including MIC values |
| `filter_nv_data` | Filter the clean data based on reporting year, species, material, etc. |
| `filter_nv_data_aggregated` | Filter the clean data based on reporting year, species, material, etc. for aggregated analysis |
| `list_filtering_values` | A list of available filtering values in the database |
| `list_nv_tables` | Lists a dataframe with information on each table in the database |
| `list_palettes` | Lists palettes used within the package |
| `plot_mdr` | Creates a plot of the data generated from `calculate_mdr` |
| `plot_occurrence_over_time` | Creates a plot of antimicrobial class resistance occurrence over time |
| `update_analyte_sens_group` | Function for updating the analyte sens group table in the database |
| `update_bacterial_category` | Function for updating the bacterial category table in the database |
| `update_bacterial_group` | Function for updating the bacterial group table in the database |
| `update_cutoff` | Function for updating the cutoff table in the database |
| `update_material_group` | Function for updating the material group table in the database |
| `update_plate_grouping` | Function for updating the plate grouping table in the database |
| `update_report_year` | Function for updating the report year table in the database
| `update_species_groups` | Function for updating the species groups table in the database |