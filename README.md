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
library(dplyr)

#Change zip file location
zip_file_path <- "data/import/NAME_OF_EXPORT_FILE.zip" #add SUEP aor HAP data exported from SecuTrial by the Transfer-Office

#Import the zip file data
data <- zip_file_path %>% 
  read_tsExport(separator = ";", decimal = ",")
  
#Import DataDictonary file
data_dictionary_path <- "data/import/NAME_OF_DataDictonary_FILE.xlsx" #add SUEP aor HAP DataDictionary exported from SecuTrial by the Transfer-Office

# 🧪 1. Run laboratory harmonisation 
data_harmonised <- harmonise_laboratory_data_hap(data = data,
  data_dictionary_path = data_dictionary_path
)
# Select option for every harmonisation
  #harmonise_laboratory_data_suep(data = data,
  data_dictionary_path = data_dictionary_path) #use for SUEP data
#or harmonise_laboratory_data_hap(data = data, #use fpr HAP data
  data_dictionary_path = data_dictionary_path)


# 🧪2.  Run selected laboratory harmonisation
# Step 1 Run laboratory harmonisation

data_harmonised <- harmonise_laboratory_data_hap(data = data,
  data_dictionary_path = data_dictionary_path
)


# Step 2
selected_labvalue <- list(
  csv_table = c(
    "labvalue", #choose your specific laboratoryvalues and csv_table names
    "labvalue",
    "labvalue",
    "labvalue"
  ),
  csv_table = c(
    "labvalue",
    "labvalue",
    "labvalue"
  ),
  csv_table = c(
    "labvalue",
    "labvalue",
    "labvalue"
  )
)


laborvalue <- unlist(
  selected_labvalue,
  use.names = FALSE
)


dataset_selceted <- data_harmonised %>%
  select(
    any_of(c(
      "export_psn",
      "mnpvislabel",
      laborvalue
    ))
  )
#  3. Specific SI-Unit for specific or all labvalues
si_unit_override <- tibble::tribble(
  ~HAP,          ~neue_SI_Einheit, #change HAP to SUEP for SUEP
  "labvalue",  "g/L", #change labvalue to specific names
  "labvalue",  "U/L",
  "labvalue",  "U/L",
  "labvalue",  "µmol/L",
  "labvalue",    "g/L"
)

data_unit <- harmonise_laboratory_data_hap(
  data = data,
  data_dictionary_path = data_dictionary_path,
  si_unit_override = si_unit_override
)

#Specific Labvalues and Unit
# Step 1

si_unit_override <- tibble::tribble(
  ~HAP,          ~neue_SI_Einheit, #change HAP to SUEP for SUEP
  "labvalue",  "g/L", #change labvalue to specific names
  "labvalue",  "U/L",
  "labvalue",  "U/L",
  "labvalue",  "µmol/L",
  "labvalue",    "g/L"
)

data_unit<- harmonise_laboratory_data(
  data = data_hap,
  data_dictionary_path = data_dictionary_path_hap,
  si_unit_override = si_unit_override
)

# Step 2
selected_labvalue <- list(
  csv_table = c(
    "labvalue", #choose your specific laboratoryvalues and csv_table names
    "labvalue",
    "labvalue",
    "labvalue"
  ),
  csv_table = c(
    "labvalue",
    "labvalue",
    "labvalue"
  ),
  csv_table = c(
    "labvalue",
    "labvalue",
    "labvalue"
  )
)


laborvalue <- unlist(
  selected_labvalue,
  use.names = FALSE
)


dataset_selceted_hap <- data_unit_hap %>%
  select(
    any_of(c(
      "export_psn",
      "mnpvislabel",
      laborvalue
    ))
  )


# 💾 Save new dataset
write.csv(
  data_harmonised, #choose right dataset
  "data/export/data_harmonised.csv", #choose pathway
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
