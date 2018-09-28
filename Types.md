Many of the sections in the Kendo UI Core API documentation require you to set a mandatory type&mdash;configuration options, event arguments, method parameters, and fields. 

The type is specified in a code block&mdash;for example, `String`. 

> The type is case-sensitive. 

## Supported Types

The following types are available:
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
* Fully qualified Kendo UI object&mdash;For example, `kendo.data.ObservableObject`.

## Multiple Types

Multiple types are separated with a `|` (pipe). 

```
  ### item `Number|Element|jQuery`

  ### margin `Number|String|Object`

  ### margin.left `Number|String`

```

## Automatic Linking

The type names in declarations are linked to their corresponding article. Mappings that are defined in `_config.yml` can be used to link external resources or for types that fail to link automatically.

```
  type_links
      "jQuery": "http://api.jquery.com/Types/#jQuery"
```