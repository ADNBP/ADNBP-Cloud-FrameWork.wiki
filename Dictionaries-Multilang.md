# Managing multilang-contents
CloudFrameWork.io offers a very easy way to manage contents multi-language using the method: 
`$this->t('{cat}','{key}',$raw=false,$lang='');`

It will try to return a key from an array previously read from a .json file with the format: **{lang}_{cat}.json** which contains a {key}.

By default the .json files will be search in `{webapp_dir}/localize` if you didn't specified `LocalizePath`config var.

## .json format
very simple:

`{
	"key1": "conent1"
        ,"key2": "Content2"
        ,....
`
## Config values

* $this->setConf('CacheDics',true); // cache the dics to optimize the performance
* $this->setConf("LocalizePath",'{gs://bucket} or {path}'); // where are stored the .json files