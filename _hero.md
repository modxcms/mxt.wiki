The **Hero** is a feature banner that works in conjunction with the `page_img` TV. Wikipedia definition of the [web page hero](http://en.wikipedia.org/wiki/Hero_image). 

The TV `hero_banner` is a checkbox to enable the chunk 

The MXT Feature Call to be placed where you want it rendered:

```
[[$mxt.feature_hero_[[++mxt.theme]]]]
```

##Example:
```
[[*hero_banner:is=`yes`:then=`
  <div class="hero-banner">[[*page_img:notempty=`&lt;img src="[[*page_img]]">`]]</div>
`]]
```