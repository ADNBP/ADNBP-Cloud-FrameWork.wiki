# SystemViews: 
http://cloud.adnbp.com/CloudFrameWorkService/ViewsExplorer

This Service allows to create fast views from the local data model or remote data models using a CF remote interface.
# Fields
To create a View you will have the following fields:
* **SystemView_DirectoryOrganization_Id**
* Others
* **SystemView_Filters**

### SystemView_Filters
In this box we will write in each line the name of the field that we want to be a filter with the format: `field_name=option1[,option2[,..]]`. The options are:
* autoselect: it will calculate the different values in a simple select
* autoselect,required: the autoselect always will have a value