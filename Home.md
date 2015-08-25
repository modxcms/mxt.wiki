# Themes in MODX
"True" theming in MODX (building themes that are interchangeable with each other) requires a strict set of standards and rules to rein in the ultimate flexibility of the platform. This wiki attempts to establish those conventions.

It's worth noting now, the caveat that themes developed according to these conventions would be interchangeable with each other, but they won't necessarily be interchangeable with any other MODX site. There's just no way to bridge that gap, other than rather tedious manual work.

However, once a site is "compatible" — either it was built from scratch using a compatible theme, or it was converted manually — it _should_ be compatible with all other compatible themes.

## Basic Requirements for Interchangeable Themes in MODX
#### _(and the reasons behind them)_

### Templates
The primary key (PK) for Templates is ID, and they auto-increment. If we don't want to change the `[[*template]]` value for every Resource in a site when a new theme is installed, we have to assume the Template-Resource relation and Template ID assignment is immutable. Further, for the sake of assigning relevant TVs to Templates (and the Resources that use them, e.g. "Blog Posts"), we must decide on a standard set of TVs to related to specific Template IDs, and conform every site to this structure.

To solve this problem, one possibility is to have a "base" package that drops the following tables and replaces them with our structured ones:
`modx_site_templates`
`modx_site_tmplvars`
`modx_site_tmplvar_templates`

Plus any custom tables that we deem to be necessary for themes, like ClientConfig for example.

It could be argued that it's heavy-handed to drop tables and insert our own, and obviously this "base" package would need big, loud warnings about irreversible database operations, but we don't as yet see any other way to enforce the structure we need for truly interchangeable themes. For new sites, it wouldn't be an issue. For sites already compatible, you wouldn't install the base package again — it already conforms.

If we adopt this model, then as per the section on Chunks below, any theme package would actually contain only Chunks, and static asset files.

### Resources
Similarly to Templates, Resources are also PK'd on ID, so a compatible theme will never refer to any Resource by ID. `[[*id]]`, `[[+id]]`, `[[*parent]]`, `[[+parent]]`, `[[++site_start]]` — these are of course fine. The lattermost could be extrapolated to custom settings, but that opens up a whole can of worms. Do we really want theme end users to have to set a bunch of IDs in settings? Maybe, maybe not — worth discussing.

### Chunks
Chunks will almost certainly be the mainstay of any true theming system in MODX, because they are called by "name". So we can play with the way we name Chunks to make them "themeable". For example, this might be the "BaseTemplate" for interchangeable themes:
```
[[$mxt.[[*content_tpl]]_start_[[++mxt.theme]]]]
[[$mxt.[[*content_tpl]]_header_[[++mxt.theme]]]]
[[$mxt.[[*content_tpl]]_content_[[++mxt.theme]]]]
[[$mxt.[[*content_tpl]]_footer_[[++mxt.theme]]]]
[[$mxt.[[*content_tpl]]_end_[[++mxt.theme]]]]
```

In this example, _if_ a site used only this Template, or Templates very similar to this, then changing a System Setting `[[++mxt.theme]]` will swap out all Chunks being used, and `[[*content_tpl]]` sets a more specific layout variable. The value for this TV is: `Page==page||Listing==listing||Gallery==gallery`.
If a theme has no need for a certain Chunk on that list, it cannot omit it — it must simply be empty, and Template must remain untouched.


###Assets

Static Theme Assets will be stored in this folder:

```
assets/mx-themes/theme-name
```

The folder hierarchy should be:

  - screenshot.jpg
  - readme.md
  - /css
  - /js
  - /images