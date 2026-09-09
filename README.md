# harmonlabr
Unit Harmonisation for laboratory values  in SUEP and HAP NAPKON cohort
Import, primary coding and export functions for data of the National Pandemic Cohort Network NAPKON.
 How to use this package
Using this package, you can import SÜP, HAP data exported from SecuTrial by the Transfer-Office, set variable and value labels, format date variables, perform primary coding, as well as export the data.
Step-by-Step Guide
1.	Install a R runtime environment and git on your computer. Provide Internet access.
2.	Create a R file and put the following code inside:
library(epicodr)
zip_file_path <- ""data/import/NAME_OF_EXPORT_FILE.zip"

# Import the zip file data
data <- zip_file_path %>% 
  read_tsExport(separator = ";", decimal = ",")
#Import DataDictonary file
data_dictionary_path <- ""data/import/NAME_OF_DataDictonary_FILE.xlsx"
#Run laboratory harmonisation 
data_harmonised <- harmonise_laboratory_data_hap(data) 

  #harmonise_laboratory_data_suep(data)
#or harmonise_laboratory_data_hap(data)


#Save new dataset
write.csv(
  data_harmonised,
  "data/export/data_harmonised.csv",
  row.names = FALSE,
  fileEncoding = "UTF-8-BOM"
)


#Run specific laboratory harmonisation
# 
lab_vars <- list(
  stv1 = c("gec_bga_po2",
            "gec_bga_po2_u"),
    
  
  stv2 = c( "bc_retic",
             "bc_retic_u"
    
  ),
  
  fuv2 = c("tsh",
           "tsh_u"
  
  )
)

lab_vars <- list(
  cc01 = c("labcc_0031",
           "labcc_0032"),
  
  
  cc02 = c( "labcc_0201",
            "labcc_0202"
            
  ),
  
 blut = c("lab_0041",
           "lab_0042"
           
  )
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

#Run specific unit laboratory harmonization
si_unit_override <- tibble::tribble(
  ~SUEP, ~neue_SI_Einheit,
  "gec_alt", "U/L",
  "glc", "mmol/L",
  "gec_crp", "mg/L",
  "trypt", "µg/L"
)
data_unit_harmonised <- harmonise_unit_laboratory_data_suep(data)
#or harmonise_unit_laboratory_data_hap(data)


##Run specific unit and specific laboratory harmonization
lab_vars <- list(
  stv1 = c("gec_bga_po2",
           "gec_bga_po2_u"),
  
  
  stv2 = c( "bc_retic",
            "bc_retic_u"
            
  ),
  
  fuv2 = c("tsh",
           "tsh_u"
           
  )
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
