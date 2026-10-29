# 🧪 harmonlabr
Unit harmonisation and preprocessing of laboratory data from the SUEP and HAP NAPKON cohorts.
harmonlabr provides functions for importing, harmonising, and exporting laboratory data from the National Pandemic Cohort Network (NAPKON).
The package is designed to make laboratory data processing reproducible, consistent, and easy to use ,even without extensive R programming experience.


# 🚀 Quick Start
Using this package, you can import SUEP and HAP data exported from SecuTrial by the Transfer-Office, set variable and value labels, format date variables, perform primary coding, as well as export the data.
Step-by-Step Guide
1.	Install a R runtime environment and git on your computer. Provide Internet access.
2.	Create a R file and put the following code inside:

# 🧑‍💻 Step-by-step
Create a new R script, install and  load the package:
```r
#Install package remotes
if(!require(remotes)) install.packages("remotes")

#Install package epicodr
remotes::install_github("nukleus-ecu/epicodr@*release")
# Install package harmonlabr
remotes::install_github("postcovidresearcher/harmonlabr")

#Load packages
library(epicodr)
library(harmonlabr)

#Change zip file location
zip_file_path <- "data/import/NAME_OF_EXPORT_FILE.zip"

#Import the zip file data
data <- zip_file_path %>% 
  read_tsExport(separator = ";", decimal = ",")
  
#Import DataDictonary file
data_dictionary_path <- "data/import/NAME_OF_DataDictonary_FILE.xlsx"

# 🧪 Run laboratory harmonisation 
data_harmonised <- harmonise_laboratory_data_hap(data = data,
  data_dictionary_path = data_dictionary_path
)

  #harmonise_laboratory_data_suep(data)
#or harmonise_laboratory_data_hap(data)





# 🎯 Run specific laboratory harmonisation
#Change csv_table to specific CSV File name
#Change laboratory_column_name and laboratory_column_name_unit to specific column name of Laboratoryvalue and
# Unit(same name end with _u)

lab_vars <- list(
  csv_table = c("laboratory_column_name",
            "laboratory_column_name_unit"),
    
  
lab_vars <- list(
  csv_table = c("laboratory_column_name",
            "laboratory_column_name_unit"),
  lab_vars <- list(
  csv_table = c("laboratory_column_name",
            "laboratory_column_name_unit")
  )
  
 

lab <- data

lab <- lapply(names(lab_vars), function(tab) {
  
  data[[tab]] %>%
    dplyr::select(
      export_psn,
      mnpvislabel,
      dplyr::any_of(lab_vars[[tab]])
    )
  
}) %>%
  rlang::set_names(names(lab_vars))

data_harmonised <- harmonise_laboratory_select_data_hap(lab)
  #harmonise_laboratory_select_data_suep(lab)
#or harmonise_laboratory_select_data_hap(lab)

# ⚖️Run specific unit laboratory harmonization
si_unit_override <- tibble::tribble(
  ~SUEP, ~neue_SI_Einheit,
  "gec_alt", "U/L",
  "glc", "mmol/L",
  "gec_crp", "mg/L",
  "trypt", "µg/L"
)
data_unit_harmonised <- harmonise_unit_laboratory_data_suep(data)
#or harmonise_unit_laboratory_data_hap(data)


# ⚖️🎯 Run specific unit and specific laboratory harmonization
#Change csv_table to specific CSV File name
#Change laboratory_column_name and laboratory_column_name_unit to specific column name of Laboratoryvalue and Unit (same name end with _u)

lab_vars <- list(
  csv_table = c("laboratory_column_name",
            "laboratory_column_name_unit"),
    
  
lab_vars <- list(
  csv_table = c("laboratory_column_name",
            "laboratory_column_name_unit"),
  lab_vars <- list(
  csv_table = c("laboratory_column_name",
            "laboratory_column_name_unit")
  )
  
 
lab <- data

lab <- lapply(names(lab_vars), function(tab) {
  
  data[[tab]] %>%
    dplyr::select(
      export_psn,
      mnpvislabel,
      dplyr::any_of(lab_vars[[tab]])
    )
  
}) %>%
  rlang::set_names(names(lab_vars))

si_unit_override <- tibble::tribble( #an die namen des datensatzes anpassen
  ~SUEP, ~neue_SI_Einheit,
  "gec_alt", "U/L",
  "glc", "mmol/L",
  "gec_crp", "mg/L",
  "trypt", "µg/L"
)


data_harmonised_unit_selected <- harmonise_laboratory_unit_selected_data_suep(lab)
#or harmonise_laboratory_unit_selected_data_hap(lab)



# 💾 Save new dataset
write.csv(
  data_harmonised,
  "data/export/data_harmonised.csv",
  row.names = FALSE,
  fileEncoding = "UTF-8-BOM"
)
```
# 📄 License
This project is licensed under the MIT License. See the [LICENSE](LICENSE) file for details.

# 🔗 Dependencies

This project uses the following package:

- [epicodr]([https://github.com/katharina-wendt-2000-ux/harmonlabr](https://github.com/nukleus-ecu/epicodr))

`epicodr` is licensed under the MIT License. See the [LICENSE](LICENSE_epicodr)

Copyright (c) 2022 Institute of Clinical Epidemiology and Biometry, Universitätsklinikum Würzburg, Germany.
