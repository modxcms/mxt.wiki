###Page Header

> Category: Templates

Depending on the theme, class names and ID's will vary. The basic block should be:

```
<header>
<nav>
<ul>
[[getResources? &parents=`0` &depth=`0` &limit=`0` &sortby=`{"menuindex":"ASC"}` &tpl=`mxt.nav-item`]]
</ul>
</nav>
</header>
```

---

####Dig Deeper:

Logo Link Setup:
```
<a href="[[~[[++site_start]]]]"><img src="[[++mxt.default_theme_img]]" id="logo" alt="[[++site_name]]" /></a>
```

Nav Item Template: [mxt.nav-item](_nav-item)
