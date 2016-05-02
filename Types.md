Many of the sections have a mandatory type&mdash;configuration options, event arguments, method parameters, and fields. 

The type is specified in a code block&mdash;for example, `String`. 

> **Important** 
>
> The type is case sensitive. 

## Supported Types

Below are listed the supported types.

* String
* Number
* Object
* Array
* Function
* Date
* Boolean
* jQuery&mdash;The result of a jQuery operation.
* jqXHR&mdash;The jQuery version of the `XMLHttpRequest`.
* Element&mdash;A DOM element.
* Fully qualified Kendo UI object&mdash;for example, `kendo.data.ObservableObject`.

## Multiple Types

Multiple types are separated by using a `|` (pipe). 

**EXAMPLES**

```
### item `Number|Element|jQuery`
```

``` 
### margin `Number|String|Object`

### margin.left `Number|String`

```

## Automatic Linking

The names of types in declarations will be linked to their corresponding article.

Mappings defined in `_config.yml` can be used to link to external resources or for types that fail to link automatically.

**EXAMPLE**

````
type_links
    "jQuery": "http://api.jquery.com/Types/#jQuery"
```