<a name="Up"></a>
# Cloud Service Reporting
This class has been created to facilitate data explorer and to make easy the report creation. Here you will find the global documentation of the class with examples. Also is interesting to know data all $data paramaters can be passed using a json structure or a php structure.

- [x] [Basic Coding](#Basic)
- [x] [Creating a Cube from SQL](#createCubeFromQuery)
- [x] [Getting data from Cube](#getCube)
- [x] [Types of Report](#Types)
- [x] [Type header](#Header)
- [x] [Types row and col](#RowsCols)
- [ ] Type container
- [ ] Type simpletable
- [ ] Type table
- [ ] Type buttoninfo
- [ ] Type barcode
- [ ] Type tree
- [ ] Type dygraph

[Up](#Up)
<a name="Basic"></a>
## Basic Coding:
It only requires a logic file with the following structure:
```php
// Class loading and object creation
$this -> loadClass('reporting/CloudServiceReporting');
$report = new CloudServiceReporting();

// Uses the methods to report
 ....
 ....

// This logic uses reporting output.
$this -> setConf("templateVarContent", "output");
$output = $report -> output();
if($report->error) $this->addError($report->errorMsg);
```

[Up](#Up)
<a name="createCubeFromQuery"></a>
## Creating a Cube from SQL:
Assuming you have configured the platform correctly to connect a mysql server data base you can prepare cubes of data preparing some queries:
```
// in the Query don't user SELECT.. start for the fields. To substitute fields user %s in {query}
$report->createCubeFromQuery((string){cube_name},(string){query},(array){substitution values});
```
example:
```
$report->createCubeFromQuery('cube1'
    ,'*
    from  YourTable where YourField1  = "%s" and year(YourField2)  = %s 
    order by YourField1 DESC',array("value1",number2)));
```
Once you have a cube, you can explore info and get results through the following methods:

[Up](#Up)

<a name="getCube"></a>
## Getting data from Cube:
Once you have created a cube you will find different methods to access the the data. :
```
// Return a cube optionally reduced with {conditions}
$report->getCube((string){cube_name}[,(string){fields separated by ,}[,(array){conditions}]]);
```
example:
```
$report->getCube('cube1');
$report->getCube('cube1','YourField1,YourField2');
$report->getCube('cube1','YourField1,YourField2',['YourField1'=>1]);
```
The examples below return an array [0..n][Field1,..Fieldn] from 'cube1' created previously

[Up](#Up)

 ### Getting data out: queryDataGroup;
```
$report->queryDataGroup((string){cubename},(array){fields},(multitype){rows_group_fields},(multitype){cols_group_fields}[,(array){condition});
```

[Up](#Up)
<a name="Types"></a>
## Type of reports:
This class has implemented the method: `$report -> add(string $type[,mixed $param1 [,mixed $params2[,..]]]);`
The following $types of reports and widgets are supported:
* header
* row
* col
* container
* simpletable
* table
* buttoninfo
* barcode
* tree
* dygraph

[Up](#Up)
<a name="Header"></a>
## header
![Header](http://drive.google.com/uc?export=view&id=0B5Hz2q4YesjSTUdVT2dXNjNNYWs)
```php
$data = '{
            "title":"MY TITLE"
            ,"subtitle":"MY SUBTITLE"
            ,"sparks":[
                {"title":"Spark1 Title"
                 ,"subtitle":"Spark1 subtible €"
                 ,"color":"{color code}"
                 ,"ico":"{widget name}"
                 ,"data":"1,2,3,4,5"
                 }
                ,{"title":"Spark1 Title"
                 ,"subtitle":"Spark2 subtible €"
                 ,"color":"{color code}"
                 ,"ico":"{widget name}"
                 ,"data":"1,2,3,4,5"
                 }
                ,...
            ]
         }';
/* Also you could use a php array like:
$data = array('title'=>'MY TITLE'
       ,'subtitle'=>'MY SUBTITLE'
       ,'sparks'=>array(array('title'=>Spark1 Title,..),array('title'=>Spark2 Title,..)));
*/
$report ->add('header',$json);
```
* {color code} cab be: blue, green, etc.. // Pending to link with examples.
* {widget name} can be: user, bluetooth, etc.. check in [fontawsome](https://fortawesome.github.io/Font-Awesome/icons/)

[Up](#Up)
<a name="RowsCols"></a>
## rows and cols
You can organize the page in a grid defined by rows and cols to put inside other elements. User de following types:
* $report->add('row');
* $report->add('col',int $cols); // normally $cols has to be 1 (full page) to 12 (1/12 of page)

_You can not nest rows and cols inside a col, so if you add a row after a col, this last one will be previously closed_

```php
$report->add('row');
$report->add('col', 12); // full page
// Write here report content ...
$report->add('row');
$report->add('col', 6); // Half page
// Write here report content ...
$report->add('col', 6); // Half page
// Write here report content ...
```

[Up](#Up)