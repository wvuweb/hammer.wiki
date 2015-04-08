# Keys

##edit_mode

The `edit_mode:` key belongs to the `<r:edit_mode_only/>` radius tag.

`edit_mode` value can either be `true` or `false`, defaults to false if key doesn't exist in `mock_data.yml`

```XML
<r:edit_mode_only>
  <div>This will only show in cleanslate admin.  Never on the public view</div>
</r:edit_mode_only>
```

##shared_themes

The `shared_themes:` key belongs to the `<r:partial />` radius tag.

```XML
<r:partial name="layouts/masthead--v1" theme="Code" />
```

```YAML
shared_themes:
  "Code":
    "layouts/masthead--v1": "code"
```

In the example above the first thing to notice is the "Code" key under `shared_themes`.  This key separates out all the theme paths by the "name" of the Theme as CleanSlate has them stored.  This key should be the same as the `theme="Code"` attribute of the `<r:partial>` tag.

The paritial path `layouts/masthead--v1` key should be the same value as the `name="layouts/masthead--v1"` attribute of the `<r:partial>` tag.  It must also have a value to which the theme `code` folder is checked out on your computer. (ie.  ~/Sites/cleanslate_themes/code). 

For a more detailed example see: [Example of Hammer Mock Data File](#example-of-a-mock_datayml-file)

##editable_region

The `editable_region:` key belongs to the `<r:editable_region />` radius tag.

```XML
<r:editable_region name="division-summary__header">
```

```YAML
editable_region:
  main: "Lorem ipsum dolor sit amet"
```

In this use case the name of the editable region must exist under a editable_region parent key.  Unlike mock_builder hammer uses these parent keys to enable more flexibility in keys names for future radius tags that may later exist.

The content block of the `main` region can take the pipe parameter as well for using html output.

```YAML
editable_region:
  main: |
   <h2>Any HTML</2>
   <p>Lorem ipsum dolor sit amet</p>
```

##site_name
The `site_name:` key refers to the site name of the theme (ie. Diversity, ITS, English).

```XML
<r:site_name />
```

```YAML
site_name: "My Awesome Site"
```

##page:{attr}
The `page:` key refers to the **current page** being viewed in hammer.  

The keys under `page:` mimic the basic radius tag attributes of a [CleanSlate](http://cleanslatecms.wvu.edu) page.  

This include the following attributes:

`id:, name:, slug:, meta_description:, title:, alternate_name:, depth:`

See [Example of Hammer Mock Data File](#example-of-a-mock_datayml-file)
