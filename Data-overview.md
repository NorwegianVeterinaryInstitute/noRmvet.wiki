This page contains descriptions of the data frames contained within the package.

### am_groups
This data frame holds information on which PJS codes corresponds to which antimicrobial substance, and their overall antimicrobial class.
The data frame contains three columns:
- **analyttkode_sens**: PJS substance code
- **substans**: The antimicrobial substance
- **analyttkode_gruppe**: The antimicrobial class of the substance

### cutoff_data
This data frame holds information on the cutoffs defined for each substance for each bacterial species. Note that this table holds all defined cutoffs, even old ones. The data defined within the database only holds the actively used cutoffs.
The data frame contains seven columns:
- **cut_off_gruppe**: The species for which the cutoffs are defined for
- **analyttkode_sens**: PJS substance code
- **cut_off**: The cutoff value
- **dato**: Date of cutoff definition
- **kilde**: From where the cutoff value was defined
- **mo**: Which species that are grouped within cut_off_gruppe
- **substans**: The name of the substance


### panel_ranges
This data frame holds information on the panels used for sensitivity testing of the bacterial isolates. This includes the panel names, the substances in the panels, and their max and min testing ranges in mg/L. 
The data frame contains eight columns:
- **report_year**: The respective year where the panels were used
- **bakterie_gruppe**: The bacterial species
- **bakterie_kategori**: What group of bacteria, i.e. indicator, zoonotic, etc.
- **panel**: The name of the panel used
- **plate_def**: The plate definition, e.g. plate1, plate2 etc., defined from which panels were used. Plate2 is always defined as the SensiTitre TREK EUVSEC2 panel
- **substans**: The antimicrobial substance in the panels
- **range_min**: The lowest testing concetration of the substance within the panel
- **range_max**: The highest testing concentration of the substance within the panel

### species_codes
This data frame holds information on the species codes defined within PJS. It has two columns:
- **artkode**: The species code
- **art**: The species name