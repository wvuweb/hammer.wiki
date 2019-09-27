## Dive into Mock Data!

Mock data will make your template design workflow easier.

### What is mock data?
The `mock_data.yml` file is just a simple YAML file. 

If you don't know what YAML is here is a link that will help explain: [What is a YAML file?](http://learnxinyminutes.com/docs/yaml/).  

The short and sweet of it is that the `mock_data.yml` is a data store.  it allows you to dynamically fill the your templates radius tags so you can quickly iterate on theme styles for your CleanSlate themes with out the git commit/push workflow.

## Supports
1. Hammer allows [embeddable Ruby code](https://github.com/wvuweb/hammer/wiki/Mock-Data#embeddable-code)
1. Support for [Faker](https://github.com/wvuweb/hammer/wiki/Mock-Data#faker) objects to help prefill content.
1. Mock Data can be split into [partials](https://github.com/wvuweb/hammer/wiki/Mock-Data#partials) to help with longer `mock_data.yml` files.

## Partials

If you have a large mock data set say under your `editable_regions:` key you can copy and paste that key into a new file and save it in a directory named `./data/` at the root of your theme.  If this directory does not already exist in your theme you will have to create it. 

Then replace the key `editable_regions:`in the `mock_data.yml` and add the following code 

```yaml
<%= YAML::include("editable_regions.yml") %>
```

This code snippet tells hammer to look for the file named `editable_regions.yml` in the `./data/` directory and include it.

You **must** partial whole keys, not their content, YAML will throw and error and your pages wont load.

**DON'T DO**
```yaml
site_menu: |
  <%= YAML::include("site_menu.yml") %>
```

**DO**
```yaml
some_other_key: |
  "Key content"

<%= YAML::include("site_menu.yml") %>
```
site_menu.yml with contents of:
```yaml
sub_menu: |
  <ul>
    <li>...</li>
    ...
  </ul>
```

You can also have subfolders under `./data/`, just make sure to include the subfolder in the path: 
```yaml
<%= YAML::include("menus/site_menu.yml") %>
```

## Shared Themes

Shared themes are a way to easily re-use code structures that appear on many sites. A good example is the [Code](https://stash.development.wvu.edu/projects/CST/repos/code/browse) theme. The Code theme comes pre-installed in the [CleanSlate Toolkit](https://github.com/wvuweb/cleanslate-toolkit) theme `mock_data.yml`.  

```
shared_themes:
  "CleanSlate Theme Name":  "Local Folder"
```

Example:

```
shared_themes:
  "Code": "code"
```

#### Prior to Hammer v1.1.3 [this format is now depreciated](https://github.com/wvuweb/hammer/wiki/Mock-Data#shared-themes-syntax)

To properly link shared partials you will need 3 things.  

1. Name of that same theme installed in CleanSlate
1. Path to the shared partial.
1. Folder name of local checked out theme  eg:  `~/Sites/cleanslate_themes/{name}`

``` 
shared_themes:
  "(1) Theme Name":
    "(2) Path": "(3) Local Folder Name"
```

An example: 

```yaml
shared_themes:
  "Code":
    "layouts/masthead--v1" : "code"
    "layouts/masthead--v1" : "code"
    "layouts/footer__contact--v1": "code"
    "layouts/footer__credits--v2": "code"
    "layouts/footer__icons--v1": "code"
    "layouts/browser-update-org--v2": "code"

  "OtherSharedTheme":
    "layouts/shared-partial" : "other-shared-theme"
```

## Embeddable Code

Hammer `mock_data.yml` can also use Ruby code to [manipulate strings](http://www.tutorialspoint.com/ruby/ruby_strings.htm "Ruby Strings") or create menus as well as [Faker objects](https://github.com/stympy/faker) to auto-generate words, paragraphs, and sentences.

### Embedded Ruby Code

**Example of embedded ruby code in an ancestor_menu tag**

```yaml
ancestor_menu: |
  <% pages = %w(Page1 Page2 Page3 Page4 Page5) %>
  <ul>
    <% pages.each do |page| %>
      <li><a href="#"><%= page %></a></li>
    <% end %>
  </ul>
```

### Faker

[Faker](https://github.com/stympy/faker) is a library for generating fake data such as names, addresses, and phone numbers.

For more information: [https://github.com/stympy/faker](https://github.com/stympy/faker)

**Faker usage example auto generating paragraphs, names, titles, etc...**

```yaml
editable_region:
  main: |
    <%= Faker.paragraphs(2) %>
  contact: |
     <div class="name"><a href="mailto:<%= Faker::Internet.email %>"><%= Faker::Name.name %></a></div>
     <div class="title"><%= Faker::Name.title %></div>
     <div class="addr"><%= Faker::Address.street_address %> <%= Faker::Address.city %> <%= Faker::Address.zip %></div>
```
### Advanced functionality

#### `mock_data.yml` key overrides.

You can override the global `mock_data.yml` file in two ways.

**Template YML file based override**

* Create a YAML file named with the same filename as your view eg: `frontpage.html` as `frontpage.yml`.  
* Save the file in the `root` of your theme
* Any keys in `frontpage.yml` will now load and override those from `mock_data.yml` when viewing `frontpage.html` template view.

**Embeddable Ruby based override**

* The ruby instance variable `@request_path` is now available to code in `mock_data.yml`
* Create some code in your key that references @request_path such as:
```yaml
editable_region:
  some_region: |
    <% if @request_path.basename.to_s == 'frontpage.yml'%>
      <p>This content will show when looking at frontpage.yml</p>
    <% else %>
      <p>This content will show when looking at any other template</p>
    <% end %>
```
* The above code if true will show the first `<p>` if false the second `<p>`.

#### CleanSlate Page Properties

You can mock both page data and page javascript.  While this content usually relies on [CleanSlate](http://cleanslatecms.wvu.edu) to store the data you can easily store the data in your `mock_data.yml` the only gotcha is that hammer does not really understand pages, and will load the same data for every page.

##### Custom Page Javascript

**NOTE** Javascript key on the page key needs to be followed by a `|` just like an HTML block otherwise `YAML` will complain.

```yaml
  page:
    id: 12
    name: some-page-name
    ...
    javascript: |
      alert('javascript here');
      console.log('can be multiple lines');
      confirm('will be inserted before the body tag close');
```

##### Custom Page Data

[CleanSlate](http://cleanslatecms.wvu.edu) custom page data is a powerful tool in your template creation arsenal.  To be able to mock this functionality just add the `data` key to the `page` key in your `mock_data.yml` file.  The `data` key is then followed with your custom data names and their values.

```yaml
  page: 
    id: 12
    name: some-page-name
    ...
    data:
      some_var_name: true
      some_other_name: |
        <h1>Can Store HTML if you want as the value</h1>
```

#### Get Page
`<r:get_page id="123"></r:get_page>` tag changes the current pages data context of it's contained tags.  `<r:get_page/`> uses the `mock_data.yml` files `pages:` key and looks for a page with the `id: 123` and then loads that pages data for output.

```yaml
page:
  name: Hammer is awesome

pages:
  - id: 122
    name: Not this page
  - id: 123
    name: This page is sweet
```

```html
<r:page:name />        #Generates: Hammer is awesome

<r:get_page id="123">
  <r:page:name />      #Generates: This page sweet
<r:get_page/>
```

#### Work Flow Integration/Preprocessors

Get down with preprocessors:
  
[How to Gulp](https://github.com/wvuweb/hammer/wiki/Gulp-Task-Runner)

[How to Grunt](https://github.com/wvuweb/hammer/wiki/Grunt-Task-Runner)



## Example of a `mock_data.yml` file

**Example:** Mock data file for cleanslate/hammer

```yaml
hammer_nav:                                     # hammer navigation controls
  disabled: false                               # disabled         -- accepts true | false, default: false

edit_mode: false                                # edit mode        -- accepts true | false, default: false

show_editable_regions: false                    # show editable region border
                                                #                  -- accepts true | fasle, default: false
shared_themes:                                  # shared_themes are defined by
  "Code": "code"                                # <r:partial name="file/path" theme="theme-name"/>


editable_region:
  main: This is content for the main editable region. Change what it says in the mock_data.yml file.
  sidebar: Sidebar stuff.
  contact: |
    <p><strong>Division of Virginia West Advancement</strong></p>
    <p>1111 WVU Road Suite 250 | P.O. Box 6202 | Morgantown, WV 26506-6202</p>
    <p><strong>Phone:</strong> 304.293.5600 | <strong>Fax:</strong> 304.293.8279 | <strong>Email:</strong> <a href="mailto:firstname.lastname@mail.wvu.edu">firstname.lastname@mail.wvu.edu</a></p>

site:
  id: 26
  name: "This is my site name"
  domain: "domain.wvu.edu"
  data:
    anykey: "This can be any value"
    anotherkey: "Another Value"

root: true

page:
  id: 1 # This number must match the ID of the current blog you want to display
  name: "Test Page 1"
  slug: "test-page-1"
  meta_description: "Hello World"
  title: "This is the best Test page ever!"
  alternate_name: "Some other name"
  depth: 1
  updated_at: today
  created_at: two weeks ago
  published_at: now
  default_page: true
  tags:
    - "some_value"
    - "some_other_value"
  data:
    some_key: some_data_value
    another_key: some_other_value
  content:
    shared_content: |
      <p><%= Faker::Lorem.paragraph(2) %></p>
      <p><%= Faker::Lorem.paragraph(2) %></p>
    shared_content_2: |
      <p><%= Faker::Lorem.paragraph(2) %></p>
      <p><%= Faker::Lorem.paragraph(2) %></p>
  javascript: |
    alert('hello world, i am some javascript inserted before the body tag close from mock_data.yml');

pages:
  - id: 2
    name: "Study of Birds"
    slug: "study-of-birds"
    url: "#study-of-birds"
    meta_description: <%= Faker::Lorem.paragraph(5) %>
    title: "Study of Birds"
    alternate_name: "Ornithology"
    depth: 1
    updated_at: today
    created_at: two weeks ago
    published_at: now
    tags:
      - "some_other"
    data:
      some_key: some_data_value
      another_key: some_other_value
    content:
      shared_content: |
        <p><%= Faker::Lorem.paragraph(2) %></p>
      <p><%= Faker::Lorem.paragraph(2) %></p>
  - id: 3
    name: "Study of Fish"
    slug: "study-of-fish"
    url: "#study-of-fish"
    meta_description: <%= Faker::Lorem.paragraph(5) %>
    title: "Study of Fish"
    alternate_name: "Ichthyology"
    depth: 1
    updated_at: today
    created_at: two weeks ago
    published_at: now
    tags:
      - "some_other_value"
    data:
      some_key: some_data_value
      another_key: some_other_value
    content:
      shared_content: |
        <p><%= Faker::Lorem.paragraph(2) %></p>

if_page_depth_eq: 1
if_page_depth_gt: 1

site_menu: |
  <ul>
    <li class="active"><a href="#">Hello</a></li>
    <li><a href="#">World</a></li>
    <li><a href="#"><%= Faker::Lorem.word.capitalize %></a></li>
    <li><a href="#"><%= Faker::Lorem.word.capitalize %></a></li>
    <li><a href="#"><%= Faker::Lorem.word.capitalize %></a></li>
  </ul>

sub_menu: |
  <ul>
    <li class="active"><a href="#"><%= Faker::Lorem.word.capitalize %></a></li>
    <li><a href="#"><%= Faker::Lorem.word.capitalize %></a></li>
    <li><a href="#"><%= Faker::Lorem.word.capitalize %></a></li>
    <li><a href="#"><%= Faker::Lorem.word.capitalize %></a></li>
    <li><a href="#"><%= Faker::Lorem.word.capitalize %></a></li>
  </ul>

ancestor_menu: |
  <% pages = %w(Page1 Page2 Page3 Page4 Page5) %>
  <ul>
    <% pages.each do |page| %>
      <li><a href="#"><%= page %></a></li>
    <% end %>
  </ul>

breadcrumbs: |
  <ul class="wvu-breadcrumbs__crumbs">
    <li><a href="#">Home</a></li>
    <li class="active">Page</li>
  </ul>

blog:
  - id: 1 # This number must match the ID from the `page` key to display the content below.
    name: Blog Name
    articles:
      - article:
        id: 11
        name: "This is my most recent blog post and hopefully long enough to span two lines."
        title: <%= Faker::Lorem.sentence(1) %>
        created_by:
          first_name: <%= Faker::Name.first_name %>
          last_name: <%= Faker::Name.last_name %>
        content:
          some_region: |
            <%= Faker::Lorem.paragraph(4) %>
          some_other_region: |
            <%= Faker::Lorem.paragraph %>
        tags:
          - some-tag
          - some-other-tag
        published_at: "2 days ago"
      - article:
        id: 22
        name: <%= Faker::Lorem.sentence(1) %>
        title: <%= Faker::Lorem.sentence(1) %>
        created_by:
          first_name: <%= Faker::Name.first_name %>
          last_name: <%= Faker::Name.last_name %>
        content:
          some_region: |
            <%= Faker::Lorem.paragraph(4) %>
          some_other_region: |
            <%= Faker::Lorem.paragraph(4) %>
        tags:
          - some-other-tag
        published_at: "2 weeks ago"
      - article:
        id: 33
        name: "My First Blog Post"
        title: <%= Faker::Lorem.sentence(1) %>
        created_by:
          first_name: <%= Faker::Name.first_name %>
          last_name: <%= Faker::Name.last_name %>
        content:
          some_region: |
            <%= Faker::Lorem.paragraph(4) %>
          some_other_region: |
            <%= Faker::Lorem.paragraph(4) %>
        tags:
          - some-tag
        published_at: "6 months ago"
    archive:
      monthly:
        - item:
            date: January 2016
            count: 5
            url: '#'
        - item:
            date: December 2015
            count: 4
            url: '#'
        - item:
            date: November 2015
            count: 3
            url: '#'
        - item:
            date: October 2015
            count: 2
            url: '#'
  - id: 2 # This number must match the ID from the `page` key to display the content below.
    name: Blog Name 2
    articles:
      - article:
        id: 44
        name: <%= Faker::Lorem.sentence(1) %>
        title: <%= Faker::Lorem.sentence(1) %>
        created_by:
          first_name: <%= Faker::Name.first_name %>
          last_name: <%= Faker::Name.last_name %>
        content:
          some_region: |
            <%= Faker::Lorem.paragraph(4) %>
          some_other_region: |
            <%= Faker::Lorem.paragraph(4) %>
        tags:
          - some-tag
          - some-other-tag
        published_at: "4 days ago"
      - article:
        id: 55
        name: <%= Faker::Lorem.sentence(1) %>
        title: <%= Faker::Lorem.sentence(1) %>
        created_by:
          first_name: <%= Faker::Name.first_name %>
          last_name: <%= Faker::Name.last_name %>
        content:
          some_region: |
            <%= Faker::Lorem.paragraph(4) %>
          some_other_region: |
            <%= Faker::Lorem.paragraph(4) %>
        tags:
          - some-tag
        published_at: "3 months ago"
      - article:
        id: 66
        name: <%= Faker::Lorem.sentence(1) %>
        title: <%= Faker::Lorem.sentence(1) %>
        created_by:
          first_name: <%= Faker::Name.first_name %>
          last_name: <%= Faker::Name.last_name %>
        content:
          some_region: |
            <%= Faker::Lorem.paragraph(4) %>
          some_other_region: |
            <%= Faker::Lorem.paragraph(4) %>
        tags:
          - some-other-tag
        published_at: "2 years ago"
    archive:
      monthly:
        - item:
            date: "January 2016"
            count: 5
            url: '#'
        - item:
            date: "December 2015"
            count: 4
            url: '#'
        - item:
            date: "November 2015"
            count: 3
            url: '#'
        - item:
            date: "October 2015"
            count: 2
            url: '#'

```

## Depreciation Notices (2): Changes to mock data file syntax.

We try and make continual improvements to Hammer to make developing themes easier. Moving forward we will be adding depreciation notices for syntax changes in Hammer mock data in an attempt to reduce the clutter of previous implementations.  In this section, we will outline these changes and how to update your mock_data.yml

### [Shared Themes Syntax](https://github.com/wvuweb/hammer/wiki/Mock-Data/_edit#shared-themes)

Previous Hammer versions: 
```yml
shared_themes:
  "Code":
    "layouts/browser-update-org--v2": "code"
    "layouts/footer__contact--v1": "code"
    "layouts/footer__credits--v2": "code"
    "layouts/footer__icons--v2": "code"
  "University Relations: WVU Design System Components":
    "components/wvu-action-hero": "wvu-design-system-components"
    "components/wvu-backpage-header": "wvu-design-system-components"
```

New syntax as of Hammer version `v1.1.3`:
```yml
shared_themes:
  "Code": "code"
  "University Relations: WVU Design System Components": "wvu-design-system-components"
```

We are making this change so the developer no longer needs to declare each partial they are using, rather only mapping the Cleanslate theme name `Code` to the local folder path in the `cleanslate_theme` directory for that theme.  `"Code": "code"`  If you checked out the theme locally under a different directory name:   `"Code": "my_local_code"`.


### [Template YML override file location](https://github.com/wvuweb/hammer/wiki/Mock-Data/_edit#advanced-functionality)  

Prior to `v1.0.0` template mock_data.yml file overrides were placed in the root directory of the theme.  In order to clean this up and put similar files together these files should exist in a `/data` folder in the root of your theme.

Previous location:
```
/path-to-theme/theme/frontpage.yml  # YML would get loaded when frontpage.html was displayed.
``` 

New location as of Hammer version `v1.1.3`:
```
/path-to-theme/theme/data/frontpage.yml # YML will get loaded when frontpage.html is displayed.
``` 