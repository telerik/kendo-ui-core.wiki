Many of the sections have a mandatory "type" - configuration options, event arguments, method parameters and fields. The type is specified in a code block e.g. `String`. The type is **case sensitive**. 

## Supported types

The supported types are:

* String
* Number
* Object
* Array
* Function
* Date
* Boolean
* jQuery - the result of a jQuery operation
* jqXHR - the jQuery version of the XMLHttpRequest 
* Element - a DOM element
* fully qualified Kendo object e.g. `kendo.data.ObservableObject`

## Multiple types

Multiple types are separated via `|`. Here are a few examples:

```
### item `Number|Element|jQuery`
```

``` 
### margin `Number|String|Object`

### margin.left `Number|String`

```

## Automatic linking

Types names in declarations will be linked to their corresponding article.

Mappings defined in `_config.yml` can be used to link to external resource or for types that fail to link automatically:

````
type_links
    "jQuery": "http://api.jquery.com/Types/#jQuery"
```