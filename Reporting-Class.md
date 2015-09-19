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
                    ,"subtitle":"30"
                    ,"color":"blue"
                    ,"ico":"user"
                    ,"data":"3,4,10,3,20"}
                ,{"title":"ACTIVE Leads"
                    ,"subtitle":"40"
                    ,"color":"purple"
                    ,"ico":"user"
                    ,"data":"25,14,1"}
                ,{"title":"Checkouts"
                    ,"subtitle":"25 / 50"
                    ,"color":"purple"
                    ,"ico":"shopping-cart"
                    ,"data":"10,10,2,28"}
            ]
        }
        ';
    $report -> add('header', $info);
