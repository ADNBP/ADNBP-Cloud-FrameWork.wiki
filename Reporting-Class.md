# Creating reporting
The necessity to create reports is present every day. CloudFrameWork.io has create some resources to facilitate this process through the class `CloudServiceReporting`.
> 
    $this -> loadClass('reporting/CloudServiceReporting');
    $report = new CloudServiceReporting();
    ...
    ...
    $this -> setConf("templateVarContent", "output");
    $output = $report -> output();

With this structure in the logic you will be able to create very fast powerful reports.

## Header of the report
>
    $info = '{
            "title":"Bloombees"
            ,"subtitle":"ERP/CRM/HR Dashboard"
            ,"sparks":[
                {"title":"Int. Users"
                    ,"subtitle":"'.$report->queryData('totUsers','tot').'"
                    ,"color":"blue"
                    ,"ico":"user"
                    ,"data":"12"}
                ,{"title":"ACTIVE Leads"
                    ,"subtitle":"'.$report->queryData('WebLeads','tot').'"
                    ,"color":"purple"
                    ,"ico":"user"
                    ,"data":"25"}
                ,{"title":"Checkouts"
                    ,"subtitle":"'.$report->queryData('ActiveCheckouts','active').'/'.$report->queryData('ActiveCheckouts','tot').'"
                    ,"color":"purple"
                    ,"ico":"shopping-cart"
                    ,"data":"25"}
            ]
        }
        ';
    $report -> add('header', $info);
