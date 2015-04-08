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
  "Other Theme":
    "some/other/path": "folder"
```

In the example above the first thing to notice is the "Code" key under `shared_themes`.  This key separates out all the theme paths by the "name" of the Theme as CleanSlate has them stored.  This key should be the same as the `theme="Code"` attribute of the `<r:partial>` tag.

The paritial path `layouts/masthead--v1` key should be the same value as the `name="layouts/masthead--v1"` attribute of the `<r:partial>` tag.  It must also have a value to which the theme `code` folder is checked out on your computer. (ie. Mac/Linux: `~/Sites/cleanslate_themes/code` or Windows: `C:/user/USER/Documents/cleanslate_themes/code`). 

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

```YAML
page:
  id: 1
  name: Page Name
  slug: some-random-url-slug
  meta_description: This is the description of this site
  title: Page Title
  alternate_name: Alternate Page Name
  depth: 1
```

####date_format 
You also have date functions available in the attributes `updated_at:, created_at:, published_at`

```XML
<p class="created-on">Created on <r:date_format format="%B %-d, %Y" value="{page:created_at}" /></p>
<p class="updated-last">Last updated on <r:date_format format="%B %-d, %Y" value="{page:updated_at}" /></p>
<p class="published-last">Last published on <r:date_format format="%B %-d, %Y %r" value="{page:published_at}" /></p>
```

```YAML
page:
  ...
  created_at: Jan 1 2015 2:30PM
  updated_at: last monday
  published_at: now
```

The `date_format` tag uses ruby `strftime` function to convert a string into a formatted time.  With the help of the [Chronic](https://github.com/mojombo/chronic) gem you are able to shorthand this in your `mock_data.yml` file.  You can use terms like: `yesterday`, `tuesday`, `one week ago`, `sat 7 in the evening` and `last winter`.  See more shorthand at [Chronic's Github page.](https://github.com/mojombo/chronic)

####content

TODO: document content

####data

TODO: document data

####if_page_depth_eq & if_page_depth_gt

The `if_page_depth` and `if_page_depth_gt` keys refer to the **pages** depth in the hierarchy of your site in CleanSlate.  Hammer itself doesn't have a true concept of pages and depth.

```XML
<r:if_page_depth_gt page_depth="1">
  <p>Only show this if page depth is greater then 1</p>
</r:if_page_depth_gt>
<r:if_page_depth_eq page_depth="1">
  <p>Only show this if page depth is equal to 1</p>
</r:if_page_depth_eq>
```

```YAML
page:
  ...
  depth: 1
```

Often times these tags are used to generate different menus based on the user navigating child and parent pages within a site.  These keys will allow you to manipulate Hammer's rendering of the current template view as if the user was ascending or descending pages.

####get_page

Sometimes you want to pull content or attributes from other pages in CleanSlate.  Lets say you have the following radius tag code:

```XML
<r:get_page id="1234" >
  <p><r: page_name /></p>
</r:get_page>
```

You obviously would like to be able to mock this functionality in your theme.  Hammer however does not have the concept of pages, so you can't "pull" content from a page that doesn't exist.  

So in order to do this any content that exists inside of a `get_page` tag works like an editable region as far as hammer is concerned.  Allowing you to add the custom html you expect in your final code output so you can continue to work on your design.

In order to do this you would need to add the following to your `mock_data.yml` file:

```YAML
get_page:
  1234: "Some content"
```

You can also use the 'pipe' and pass html and [Faker](https://github.com/wvuweb/hammer/wiki/Mock-Data#faker) objects for much more complex blocks.  The id attribute allows you to have several blocks of `get_page` content:

```YAML
get_page:
  1234: |
    <p>Hello World</p>
    <p><%= Faker.Lorem.paragraph(2) %></p>
    <p><%= Faker.Lorem.paragraph(3) %></p>
  1235: |
    <h1>Yay for more content!</h1>
  4321: |
    <h1>I can haz content!</h1>
```
##pages

The pages block allows you to mock the presence of other pages in Hammer.  However as previously mentioned Hammer really doesn't understand pages.  The pages key allows you to mock this page data for use in menu generation etc.

```YAML
pages:
  - id: 2
    name: Page Title
    slug: page-title
    url: http://example.wvu.edu/page-title.html
    meta_description: This is a description of the page.
    ...
  - id: 3
    ...
  - id: 4
    ...
  - id: 5
```

The `pages` key accepts an array of "pages" each separated by a dash.  Each attribute after the dash can include all the attributes in the page key. `id:, name:, slug:, meta_description:, title:, alternate_name:, depth:, :updated_at, :created_at, :published_at`

The `pages` key is useful when you the following radius tags `<r:children:each /> <r:siblings:each /> <r:descendants:each />` if present it will also populate `<r:site_menu /> <r:sub_menu /> <r:ancestor_menu />` unless explicitly overridden.

##blog

We warned ye weary traveler. Here, there be dragons. Blog code is only partially implemented.

```YAML
blog:
  name: Blog Name
  articles:
    - article: 
      name: <%= Faker::Lorem.sentence(1) %>
      title: <%= Faker::Lorem.sentence(1) %>
      created_by: 
        first_name: <%= Faker::Name.first_name %>
        last_name: <%= Faker::Name.last_name %>
      content: |
        <p><%= Faker::Lorem.paragraph(2) %></p>
      published_at: 2 days ago
    - article:
      ...
    - article:
      ...
```