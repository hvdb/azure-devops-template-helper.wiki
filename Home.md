# Azure DevOps Template Helper

This npm module can be used to generate snippets for `Templates` used in Azure Devops.  
For `Tasks` there is a predefined json definition that can be used for sharing and act as a 'contract', currently there is none for templates.  

But as templates can be quite big and most likely consist of multiple tasks, while those templates are most of the time used within a team and people tend to have knowledge on them.  
This isn't always the case and then it will become harder to make share it in a way that other can use it.  
So in order to make this happen I created a `Template` contract, this is based on the [`Task` contract](https://raw.githubusercontent.com/Microsoft/azure-pipelines-task-lib/master/tasks.schema.json)  

For templates i have created the following [`Template` contract](https://raw.githubusercontent.com/hvdb/ado-template-helper/master/template.schema.json)  
