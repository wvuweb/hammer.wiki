# Hammer + Gulp + BrowserSync = <3

It is a good idea to understand how [BrowserSync](https://github.com/shakyShane/browser-sync) works when trying to configure it for usage with Hammer.

###Install
You will first want to install it:

`npm install browsersync --save-dev`

When you use the above command you will install the **latest version** of [BrowserSync](https://github.com/shakyShane/browser-sync) this version will more then likely be different then any of the examples contained here, or even your last projects version.  Keep this in mind.  Gulp moves quickly.

###Configure
Now configure it in your `Gulpfile.js` with some snazy tasks:

**Note** copy and pasting examples does not make things work automagically, understand them first.  If you need help with Gulp, read the [Documentation](https://github.com/gulpjs/gulp/blob/master/docs/README.md), also read articles about Gulp such as [Getting started with gulp](http://markgoodyear.com/2014/01/getting-started-with-gulp/).  A former University employee also wrote a pretty good [How To Gulp tutorial](http://travismaynard.com/writing/getting-started-with-gulp). If then you still need help, ask real nice and we'll sit down with you in a one to one training :+1: 

```javascript
// Gulp Plugins
var gulp = require('gulp'),
    browserSync = require('browser-sync');

// Browser Sync
gulp.task('browser-sync', function() {
    browserSync.init(null);
});

// Auto-reload Templates
gulp.task('reload', function () {
  gulp.src('views/**/*.html')
    .pipe(browserSync.reload({stream:true}));
});

// Watch HTML
gulp.task('watch', function () {
  gulp.watch(['**/*.html','**/*.yml'],['reload']);
});

// Use Browser Sync in Default Task
gulp.task('default', ['browser-sync']);
```
###Fire all zee missles, or just load Gulp

Now you will want to want to fire up Gulp using the `gulp` command.

With a correct configuration Gulp should dump out some text to you in the command prompt:

```
[BS] Copy the following snippet into your website, just before the closing </body> tag

<script type='text/javascript'>//<![CDATA[
document.write("<script async src='//HOST:3000/browser-sync-client.1.3.5.js'><\/script>".replace(/HOST/g, location.hostname));
//]]></script>
```
**NOTE** The above is and example that has a version to it. If you are not running the same version of this example, your configuration will more then likely not work.

This `script` tag that gulp is telling you to copy is what you ultimately need.  **HOWEVER** For Hammer integration, and to make sure you do not commit code you do not want in your theme in your repo, do not put this directly in your theme.

What you want to do is integrate this with your `mock_data.yml` file by following: [mock_data.yml with browsersync](https://github.com/wvuweb/hammer/wiki/3.-Mock-Data-FTW#browsersync)

**NOTE** The example shown again is versioned, and more then likely does not directly apply to the version you have installed. 

Here is what you need to understand about the BrowserSync Hammer integration:

1. [BrowserSync](https://github.com/shakyShane/browser-sync) needs specific javascript linked inside of your html, that is what it tells you to do after you run the `gulp` command.  
1. You though do not want this javascript in your Git Repository in your themes code base. 
1. Hammer makes this integration possible utilizing the `mock_data.yml` file and the `browsersync` and
`browsersync-data` keys.
1. However Hammer needs you to write this javascript to the theme without using `document.write` in which the gulp example contains.
1. So you will need to save this `<script>` tag in a way that does not conflict with Hammer.

So how do we rewrite the script tag without using the `document.write`?

###How to build a javascript `<script>` tag using javascript.

```javascript
1. var head = document.getElementsByTagName('head')[0];
2. var script = document.createElement('script');
3. script.setAttribute("defer", "defer");
4. script.type = 'text/javascript';
5. var src= '//HOST:3000/browser-sync-client.1.3.5.js';
6. script.src = src.replace(/HOST/g, location.hostname);
7. head.appendChild(script);
```

Line 1: This line sets a variable for the `<head>` tag.

Line 2: This line sets a variable and creates a `<script>` tag in memory.

Line 3: This line sets an attribute of `defer="defer"` on the `<script>` tag still in memory.

Line 4: This line sets the type attribute of the `<script>` tag to `text/javascript` still in memory.

Line 5: This line sets a variable called `src`.  Please note there is a full path here, not just a version number that might need changed, but the full "URL" to where BrowserSync expects to find a javascript file.

Line 6: This line uses the `src` variable and replaces the text HOST using regex with `location.hostname` then saves it to the `<script>` tags src attribute. The code `location.hostname` should return localhost if you are running the script through hammer.

Line 7: Appends this new `<script>` tag that has been built in memory to the head tag using the `head` variable from line 1.  This is just like if you had copied and pasted the code yourself.  Except now it only exists in `mock_data.yml` and never in your actual theme views.

Hammer then takes this code and injects it into all your views for you.

### OMG WTF, IT'S NOT WORKING

Make sure all your version numbers are correct, that the paths are correct, and that you don't have duplicate or uneeded code. 

**I really hope you just didn't copy and paste.**

