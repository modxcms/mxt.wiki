###Nav Items

> Category: Dynamic Templates

```
  <li id="nav-item-[[+id]]" class="nav-item[[+id:is=`[[*id]]`:then=` active-nav-item`]]">
    <a href="[[~[[+id]]]]">[[+menutitle:default=`[[+pagetitle]]`]]</a>
  </li>
```