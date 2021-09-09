### Example of generate documentation:

As documentation of templates is hard and normally it is done somewhere else, the documentation is most of te time not uptodate.  
By using the `template` definition for creating the documentation we prevent this. 

Below is an example of the generate (markdown) documentation.  
This is done using the template provided with the package, you can also provision your own documentation template.  

---- 
# createProject
*Create a project*

Here comes a lot of text that would help to know what this template does

## What does it do?

You can use this by adding the following to your yml file:   ```yaml - template: create-project/stages/default.yml@templates```


## Parameters

| Name | Type  | Description   | Default  | Required    | Extra information |
|---|---|---|---|---|---|
|azureFeedId |string |Azure feedID |3219392309 |true |Can be retrieve via x || 
|condition |boolean |The condition to execute this stage or not | |false |See: [conditions](https://docs.microsoft.com/en-us/azure/devops/pipelines/process/conditions) || 
|dependsOn |object |The stage dependency | |false | || 
|workingDirectory |string |Working directory |. |false | || 



## Usage example

```yml

- template: create-project/stages/default.yml@templates
  parameters:
    azureFeedId: ${1:3219392309}  # Required  # Can be retrieve via x
    #condition:  # Optional  # See: [conditions](https://docs.microsoft.com/en-us/azure/devops/pipelines/process/conditions)
    #dependsOn:  # Optional 
    #workingDirectory:  # Optional 
$2
```

## Meta data

Author: hvdb  
Type: stage  
Support: https://www.github.com/hvdb/ado-template-helper  
Id: create-project/stages/default.yml@templates  

### Release notes

Added more information on how to use
