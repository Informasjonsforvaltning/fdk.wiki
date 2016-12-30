# Gdoc-import
This component is a service that can download a Google sheet document from Google Docs and transform it into a DCAT compatible turtle file. The service creates a turtle file with the current date in its filename. It acts as a repository and keeps the DCAT versions, one for each day. 

# REST

## POST|GET /convert
Starts a conversion job that downloads the google sheet document and does the transformation. The output of the transformation process is returned as text/plain. The resulting turtle-file is called a *version* and is stored with the current date in its filename. If convert is run more than once on the same day, the previous file for that day is overwritten. 

## GET /versions
Lists the converted files as text/plain.

## GET /versions/latest
Returns the latest converted turtle file as text/turtle.

## GET /versions/2016-12-20
Returns the file converted on 2016-12-20 as text/turtle.