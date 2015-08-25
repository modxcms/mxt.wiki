When a resource is set as a `Listing` it can list a comma separated list when available or default to the resources children.

The MXT Feature can be called with `[[$mxt.feature_listing_[[++mxt.theme]]]]`

##Example:

```
[[[[*listing_ids:is=``:then=`-`:else=``]]getResources? 
    &resources=`[[*listing_ids]]`
    &tpl=`tpl.feature_listing_[[++mxt.theme]]`
    &sortdir=`ASC`
]]

[[[[*listing_ids:notempty=`-`:else=``]]getResources? 
    &parents=`[[*id]]`
    &tpl=`tpl.feature_listing_[[++mxt.theme]]`
    &sortdir=`ASC`
]]
```