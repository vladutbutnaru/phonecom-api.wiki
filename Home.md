# Scope
This document describes the CLI for the Phone.com API.  
Programming language: Golang (tested with versions 1.7.5 and 1.8)  
Tool for describing the API: Swagger

# Swagger definition & CLI
The swagger definition that describes the Phone.com API was developed in an earlier stage.  

The Swagger definition describes the API endpoints defined at [https://apidocs.phone.com](https://apidocs.phone.com) from 01.01.2017.  

The CLI tool uses the generated Swagger client for the Go programming language.  

There were 2 known bugs encountered for the generated Go client while developing the CLI. One is the duplication of the collectionFormat variable:
```golang
var collectionFormat = "multi"
```

To fix this bug the generated code had to be modified so that the duplicated definitions were removed.  

Other manual intervention that was needed to be done was to check if the filter (and similar parameters are empty, so that the generated lines of type:
```golang
localVarQueryParams.Add(
    "filters[id]",
     a.Configuration.APIClient.ParameterToString(filtersId, collectionFormat))
```
were modified with the included check:
```golang
if len(filtersId) > 0 {
 localVarQueryParams.Add(
    "filters[id]", 
     a.Configuration.APIClient.ParameterToString(filtersId, collectionFormat))
}
```
# Code organization
The there are 2 main Go packages that are used for the CLI operation:  
* phonecom-go-sdk
* phonecom

The **phonecom-go-sdk** package contains all the generated swagger code along with the documentation in a form of README file and \*.md files.  
The **phonecom** package contains the code that adapts the generated Swagger code for the CLI.