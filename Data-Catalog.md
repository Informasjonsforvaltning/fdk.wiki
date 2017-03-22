# Data Catalog

This application is a web application that allows users to search for dataset descriptions in the catalog. The webapp provides three pages:

*  Starter search pages
    * with theme navigation
    * with publisher navigation
*  Result page that shows a summary of the search results and their facets
*  Details page which shows a single dataset

## Page layout
The page had four sections:
- Header w/menu
- Searchbar
- Middle section (theme/publisher/result)
- Footer w/logos

## Api
The data is accessed over a read only RESTful api. 

The main resources are:
    /catalogs
    /datasets
    /publishers
    /themes
    /codes


