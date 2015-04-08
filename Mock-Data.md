## Mock Data - For the Win!
Mock data makes your life easier.

**Warning:** your text editor must be set to space based tabs at (2 spaces) or you will have issues editing your `mock_data.yml` file.

You can fix this: [Textmate How To](http://manual.macromates.com/en/working_with_text#using_spaces_instead_of_tabs),  [Sublime How To](https://www.sublimetext.com/docs/2/indentation.html), Have a different text editor? [Add your How To in the issues section](https://github.com/wvuweb/hammer/issues). 

#####So you've used mock_builder before?  Awesome, if not no worries...

If you are familar with [Mock Builder v2](https://github.com/wvuweb/mock_builder "Mock Builder v2") the Hammer  `mock_data.yml` file will look familiar if not identical to you right off the bat, However there are some differences you should be aware of.  

##Fundamental differences

Hammer allows [embeddable Ruby code](https://github.com/wvuweb/hammer/wiki/Mock-Data#embeddable-code) as well as support for [Faker](https://github.com/wvuweb/hammer/wiki/Mock-Data#faker) objects, there are also several new keys that are important to getting your theme to populate the correct data.

Hammer also has a variety of new keys for use in the `mock_data.yml` file.

[Example of Hammer Mock Data File](#example-of-a-mock_datayml-file)

###New `mock_data.yml` keys:

####edit_mode

The `edit_mode:` key belongs to the `<r:edit_mode_only/>` radius tag.

`edit_mode` value can either be `true` or `false`, defaults to false if key doesn't exist in `mock_data.yml`

```XML
<r:edit_mode_only>
  <div>This will only show in cleanslate admin.  Never on the public view</div>
</r:edit_mode_only>
```

####shared_themes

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

####editable_region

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

####site_name####
The `site_name:` key refers to the site name of the theme (ie. Diversity, ITS, English).

```XML
<r:site_name />
```

```YAML
site_name: "My Awesome Site"
```

####page
The `page:` key refers to the **current page** being viewed in hammer.  

The keys under `page:` mimic the basic radius tag attributes of a [CleanSlate](http://cleanslatecms.wvu.edu) page.  

This include the following attributes:

`id:, name:, slug:, meta_description:, title:, alternate_name:, depth:`

See [Example of Hammer Mock Data File](#example-of-a-mock_datayml-file)

####date_format 
You also have date functions available in `updated_at:, created_at:, published_at`

```XML
<p class="created-on">Created on <r:date_format format="%B %-d, %Y" value="{page:created_at}" /></p>
<p class="updated-last">Last updated on <r:date_format format="%B %-d, %Y" value="{page:updated_at}" /></p>
<p class="published-last">Last published on <r:date_format format="%B %-d, %Y %r" value="{page:published_at}" /></p>
```

```YAML
page:
  name: "<%= Faker::Company.catch_phrase %>"
  created_at: two weeks ago
  updated_at: today
  published_at: now
```

The `date_format` tag uses ruby `strftime` function to convert a string into a formatted time.  With the help of the [Chronic](https://github.com/mojombo/chronic) gem you are able to shorthand this in your `mock_data.yml` file.  You can use terms like: `yesterday`, `tuesday`, `one week ago`, `sat 7 in the evening` and `last winter`.  See more shorthand at [Chronic's Github page.](https://github.com/mojombo/chronic)

####if_page_depth_eq & if_page_depth_gt

The `if_page_depth` and `if_page_depth_gt` keys refer to the **current_page's*** depth in the hierarchy of your site.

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
  name: "<%= Faker::Company.catch_phrase %>"
  depth: 1
```

Often times these tags are used to generate different menus based on the user navigating child and parent pages within a site.  These keys will allow you to manipulate Hammer's rendering of the current template view as if the user was ascending or descending pages.

See [Example of Hammer Mock Data File](#example-of-a-mock_datayml-file)

####get_page

The `get_page:` key allow you to pull content from a specific page.  
For more information see the [`get_page` tag example](https://github.com/wvuweb/hammer/wiki/Mock-Data#advanced-get_page-key-example) below.

####blog

**Note:** The `blog:` keys are still a work in progress. Here there be dragons.

With that said the [Example of Hammer Mock Data File](#example-of-a-mock_datayml-file) file will give you and example of how to set up basic articles for you to mock up in your theme. 

Any further advanced usage of blog tags with hammer at this point may result in less then desirable results. 

Blog Tags included in this are as follows:

* `<r:blog:articles limit="{$limit}" page="{$page}" tags="{$tags}" tags_op="{$tags_op}" year="{$year}" month="{$month}" day="{$day}">`
* `<r:if_no_articles/>` 
* `<r:if_articles/>`
* `<r:select_html/>` 
* `<r:pagination/>`.

##Embeddable Code

Hammer `mock_data.yml` can also use Ruby code to [manipulate strings](http://www.tutorialspoint.com/ruby/ruby_strings.htm "Ruby Strings") or create menus as well as [Faker objects](https://github.com/stympy/faker) to auto generate words, paragraphs and sentences.

###Embedded Ruby Code

**Example of embedded ruby code in an ancestor_menu tag**

```YAML
ancestor_menu: |
  <% pages = %w(Page1 Page2 Page3 Page4 Page5) %>
  <ul>
    <% pages.each do |page| %>
      <li><a href="#"><%= page %></a></li>
    <% end %>
  </ul>
```

###Faker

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

####Advanced Functionality/Preprocessors

Get down with preprocessors:
  
[How to Gulp](https://github.com/wvuweb/hammer/wiki/Gulp-Task-Runner)

[How to Grunt](https://github.com/wvuweb/hammer/wiki/Grunt-Task-Runner)

***livereload*** key is an Advanced topic covered in further detail in the [Gulp](https://github.com/wvuweb/hammer/wiki/5.-Gulp-Task-Runner) and [Grunt](https://github.com/wvuweb/hammer/wiki/4.-Grunt-Task-Runner) task runner sections of the [Wiki](http://github.com/wvuweb/hammer/wiki "Link this to the wiki").  With this key you can enable javascript task runners such as grunt and gulp, to reload the page as you develop and save files.

***browsersync*** key is an Advanced topic covered in further detail in the [Gulp](https://github.com/wvuweb/hammer/wiki/5.-Gulp-Task-Runner) and [Grunt](https://github.com/wvuweb/hammer/wiki/4.-Grunt-Task-Runner) task runner sections of the [Wiki](http://github.com/wvuweb/hammer/wiki "Link this to the wiki").  With this key you can enable javascript task runners such as grunt and gulp, to reload the page as you develop.  BrowserSync advantage over livereload is that it allows a connection to other devices through sockets and a shared internet connection allowing you to see your updates on a mobile phone and tablet as you develop. 

####Livereload
```yaml
livereload: true
```

####Browsersync

Please visit [BrowserSync](http://www.browsersync.io/) to get the latest installation instructions. 

Newer versions of [BrowserSync](http://www.browsersync.io/) now use a built in proxy server and do not need script tag injection.  You will not need the `browsersync` or `browsersync-data` keys in your `mock_data.yml` to work with latest versions of [BrowserSync](http://www.browsersync.io/).

**3/31/2015 - THE CODE BELOW IS OUT OF DATE**

ONLY USE FOR OLD VERSIONS OF [BrowserSync](http://www.browsersync.io/)



```yaml
browsersync: true
browsersync-data: |
  var head = document.getElementsByTagName('head')[0];
  var script = document.createElement('script');
  script.setAttribute("defer", "defer");
  script.type = 'text/javascript';
  var src= '//HOST:3000/socket.io/socket.io.js';
  script.src = src.replace(/HOST/g, location.hostname);
  head.appendChild(script);

  var head = document.getElementsByTagName('head')[0];
  var script = document.createElement('script');
  script.setAttribute("defer", "defer");
  script.type = 'text/javascript';
  var src= '//HOST:3001/client/browser-sync-client.0.9.1.js';
  script.src = src.replace(/HOST/g, location.hostname);
  head.appendChild(script);
```


##Example of a `mock_data.yml` file

**Example:** Mock data file for cleanslate/hammer

```yaml

shared_themes:
  "Code":
    "layouts/masthead--v1": "code"
    "layouts/footer__contact--v1": "code"
    "layouts/footer__credits--v1": "code"
    "layouts/footer__icons--v1": "code"
    "layouts/browser-update-org--v1": "code"
  "Some Other Theme":
    "some/other/path/template": "theme-folder-name"
    "another/path/template": "theme-folder-name"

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

page:
  root: true  #accepts true | false
  id: 1
  name: "Test Page 1"
  slug: "test-page-1"
  meta_description: "Hello World"
  title: "This is the best Test page ever!"
  alternate_name: "Some other name"
  depth: 1
  updated_at: today
  created_at: two weeks ago
  published_at: now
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

pages:
  - id: 2
    name: "Study of Birds"
    slug: "study-of-birds"
    url: "#study-of-birds"
    meta_description: "<%= Faker::Lorem.paragraph(5) %>"
    title: "Study of Birds"
    alternate_name: "Ornithology"
    depth: 1
  - id: 3
    name: "Study of Fish"
    slug: "study-of-fish"
    url: "#study-of-fish"
    meta_description: "<%= Faker::Lorem.paragraph(5) %>"
    title: "Study of Fish"
    alternate_name: "Ichthyology"
    depth: 1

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
        <p><%= Faker::Lorem.paragraph(5) %></p>
        <p><%= Faker::Lorem.paragraph(3) %></p>
      published_at: 2 days ago
    - article:
      name: <%= Faker::Lorem.sentence(1) %>
      title: <%= Faker::Lorem.sentence(1) %>
      created_by: 
        first_name: <%= Faker::Name.first_name %>
        last_name: <%= Faker::Name.last_name %>
      content: |
        <p><%= Faker::Lorem.paragraph(2) %></p>
        <p><%= Faker::Lorem.paragraph(5) %></p>
        <p><%= Faker::Lorem.paragraph(3) %></p>
      published_at: 4 days ago
    - article:
      name: <%= Faker::Lorem.sentence(1) %>
      title: <%= Faker::Lorem.sentence(1) %>
      created_by: 
        first_name: <%= Faker::Name.first_name %>
        last_name: <%= Faker::Name.last_name %>
      content: |
        <p><%= Faker::Lorem.paragraph(2) %></p>
        <p><%= Faker::Lorem.paragraph(5) %></p>
        <p><%= Faker::Lorem.paragraph(3) %></p>
      published_at: 5 days ago
```

##Advanced `get_page` key example

Say you have the following radius tag code:

```XML
<r:get_page id="1234" >
  <p><r: page_name /></p>
</r:get_page>
```

You obviously would like to be able to mock this functionality in your theme.  Hammer however does not have the concept of pages, so you can't "pull" content from a page that doesn't exist.  

So in order to do this any content that exists inside of a `get_page` tag works like an editable region as far as hammer is concerned.  Allowing you to add the custom html you expect in your final code output so you can continue to work on your design.

In order to do this you would need to add the following to your `mock_data.yml` file:

```
get_page:
  1234: "Some content"
```

You can also use the 'pipe' and pass html and [Faker](https://github.com/wvuweb/hammer/wiki/Mock-Data#faker) objects for much more complex blocks.  The id attribute allows you to have several blocks of `get_page` content:

```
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