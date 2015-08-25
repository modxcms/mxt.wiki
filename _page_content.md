###Resource Content

> Category: Templates

Basic Block:

```
<main id="main">
    [[*body_tpl:is=`blank`:then=`[[$mxt.page_body_blank_[[++mxt.theme]]]]`]]
    [[*body_tpl:is=`page`:then=`[[$mxt.page_body_page_[[++mxt.theme]]]]`]]
    [[*body_tpl:is=`sidebar`:then=`[[$mxt.page_body_sidebar_[[++mxt.theme]]]]`]]
</main>
```
