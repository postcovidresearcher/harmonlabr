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


# 🧪 Run selected laboratory harmonisation
# Step 1 Run laboratory harmonisation
data_harmonised <- harmonise_laboratory_data_hap(data = data,
  data_dictionary_path = data_dictionary_path
)

# Step 2
selected_labvalue <- list(
  cc01 = c(
    "labcc_0031", #choose your specific laboratoryvalues
    "labcc_0041",
    "labcc_0051",
    "labcc_0061"
  ),
  cc02 = c(
    "labcc_0191",
    "labcc_0201",
    "labcc_0221"
  ),
  blut = c(
    "lab_0021",
    "lab_0041",
    "lab_0051"
  )
)


laborvalue <- unlist(
  selected_labvalue,
  use.names = FALSE
)


dataset_selceted_hap <- data_harmonised_hap %>%
  select(
    any_of(c(
      "export_psn",
      "mnpvislabel",
      laborvalue
    ))
  )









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
