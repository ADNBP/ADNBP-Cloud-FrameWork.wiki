# Generating your own reports with CloudServicesReporting
This class has been create to facilitate the creation of reporting using the interface integrate in ADNBP Cloud Framework.
## Starting
    $this->loadClass('reporting/CloudServiceReporting');
    $report = new CloudServiceReporting();
## Heading report
The following examples assumes the previous creation of arrays with info.

    $info = '{
        "title":"Dashboard"
        ,"subtitle":"Users"
        ,"sparks":[
            {"title":"TOTAL USERS/ORGS"
                ,"subtitle":"'.count($userData). ' / '.count(explode(',',$this->getAuthUserData("organizations_scope"))).'"
                ,"color":"blue"
                ,"ico":""
                ,"data":""}
            ,{"title":"ACCESS Last week"
                ,"subtitle":'.count($accessData['week']['users']).'
                ,"color":"purple"
                ,"ico":"arrow-circle-up"
                ,"data":"'.implode(",",$accessData['week']['days']).'"}
            ,{"title":"ACCESS Last Month","subtitle":'.count($accessData['month']['users']).'
                ,"color":"greenDark"
                ,"ico":"shopping-cart"
                ,"data":"'.implode(",",$accessData['month']['weeks']).'"}
            ,{"title":"ERRORS Last Month","subtitle":'.count($accessData['error']['users']).',"color":"red","ico":"shopping-cart","data":"'.implode(",",$accessData['error']['weeks']).'"}
        ]
    }
    ';
    $report->add('header',$info);
![Header Output](https://storage.googleapis.com/adnbp-public/images/github/CloudServiceReporting_Header.png?new)
* "ico":"{ico}" come from [Font Awesome](http://fortawesome.github.io/Font-Awesome/icons/#new)

## Showing the report
    $output = $report->output();
    $this -> setConf("templateVarContent","output");