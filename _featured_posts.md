This feature allows you to set specific resources easily to a sidebar list, or any HTML element that fits your template

The TV `fpost_ids` accepts comma separated list of IDs. You could expand this to a Resource List for easy client selection, but for global installation we have to leave that out.

The MXT Feature Call to be placed where you want it rendered:

```
[[$mxt.feature_featured_posts_[[++mxt.theme]]]]
```
The below TV can be set to accept a default Context Setting. 

##Example:
```
<ul class="widget-recent-posts">
    [[[[*fpost_ids:is=``:then=`-`:else=``]]getResources?
    &parents=`-1`
    &resources=`[[*fpost_ids:is=`default`:then=`[[++mxt.default_fposts]]`:else=`[[*fpost_ids]]`]]`
    &sortdir=`ASC`
    &tpl=`tpl.feature_featured_posts_[[++mxt.theme]]`
    &includeTVs=`1` &processTVs=`1` &tvPrefix=`tv.`
]]
	</ul>
```