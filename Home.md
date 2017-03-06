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

