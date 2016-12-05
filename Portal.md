# Portal

The portal module is a web application that allows users to search for dataset descriptions in the catalog. The webapp provides three pages:

*  Starter search pages
    * with theme navigation
    * with publisher navigation
*  Result page that shows a summary of the search results and their facets
*  Details page which shows a single dataset

## Page layout
The page had four sections:
- Header w/menu
- Searchbar
- Midle section (theme/publisher/result)
- Footer w/logos

### Results
The section is divided in two. It is controlled by two javascript files facets.js and results.js. When the user enters a query the webapp forwards it to the query service. It returns a json document which is parsed by the javascript code. The query result has an aggregation part and a hits part. 
- facets. Parses aggregations and shows the facets. When a facet is selected it becomes a filter and a new search is conducted.
- results. Parses the hits part of the query result and builds a row for each result in the choosen page language. If result doesn't contain the choosen page language then it selects the nearest language: "nb", "en", ...




