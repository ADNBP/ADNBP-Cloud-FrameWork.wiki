# SystemViews: 
http://cloud.adnbp.com/CloudFrameWorkService/ViewsExplorer

This Service allows to create fast views from the local data model or remote data models using a CF remote interface.
# Fields
To create a View you will have the following fields:
* **SystemView_DirectoryOrganization_Id**: Organization where the view will be shown
* Others
* **SystemView_Filters**: Wich fields will be have filters

### SystemView_Filters
In this box we will write in each line the name of the field that we want to be a filter with the format: `field_name=option1[,option2[,..]]`. The options are:
* `autoselect`: it will calculate the different values in a simple select
* `autoselect,required`: the autoselect always will have a value
* `currency`: the output is formatted as number with 2 decimals
* `sumresult`: the column is summed (or the group)
* `order`: the result is ordered by this field
* `externalURL[URL {fieldstoSubsitute}]`: generate an external link associated to the content of the field
