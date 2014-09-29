# DirectoryObjects: 
http://cloud.adnbp.com/CloudFrameWorkService/DirectoryObjects

This Service allows to create Objects from the local data model a CF remote interface.
# Fields
To create a View you will have the following fields:
* **Org**: Organization owner
* **List Fields**: The fields that will be shown in the list intro
* **Edit Fields**: What Fields will be used in insertion and modifications
* **Params**: Specify properties and behaviour of each field
* **Object Group**: Assign the object into a group 
* **Put Under**: Assign the object under other to create 2 levels. 
 
# Fisical Fields
DirectoryObject_Id,
DirectoryObject_LangEN,
DirectoryObject_ListFields,
DirectoryObject_EditFields,
DirectoryObject_Params,
DirectoryObject_DirectoryObjectsGroup_Id,
DirectoryObject_DirectoryObject_Id

### DirectoryObject_Params
In this box we will write in each line the name of the field that we want to be a filter with the format: `field_name=option1[,option2[,..]]`. The options are:
* `label[{text}]`: Assign a label to field
* `autoselect`: it will calculate the different values in a simple select
* `autoselect,required`: the autoselect always will have a value
* `autoselect, selectDynamic`: the autoselect always dynamic search and allows to add new values
* `currency`: the output is formatted as number with 2 decimals
* `sumresult`: the column is summed (or the group)
* `order`: the result is ordered by this field
