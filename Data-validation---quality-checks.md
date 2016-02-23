##### This section is used to document the validation and quality checks that are present in SDF manager tool.

###### Checks in Perform Checks menu
  * Find sites that include species with unknown name
  * Find sites that include species with unknown code
  * Find sites that include birds with unknown name
  * Find sites that include birds with unknown code
  * Find sites that include other species with unknown name
  * Find sites that include other species with unknown code
  * Find sites that include unknown habitat types
  * Find sites that include unknown habitat classes
  * Find sites that include unknown NUTS regions

###### Checks performed by clicking on validate button when editing a site
  * Checks if site compilation date is missing
    * If site compilation is not missing, checks if compilation date is after update date
  * In Natura2000 mode:
    * Checks if respondent name or e-mail is missing
    * Checks if respondent address or admin unit is missing
  * In Emerald mode:
    * Checks if respondent address is missing