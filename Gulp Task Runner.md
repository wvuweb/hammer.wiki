##Gulp: Whaaat the???

####What is Gulp?????

[Gulp](https://github.com/gulpjs/gulp "Gulp") is a javascript task runner that will allow you to compile your Sass, concatenate, hint/lint your javascript, and prefix your CSS all on the fly.  While [CleanSlate](http://cleanslate.wvu.edu) will do some of this functionality for you via [the `config.yml` file](https://github.com/wvuweb/cleanslate-toolkit/blob/master/config.yml), Gulp allows you to go above and beyond what CleanSlate will do for you.

####What does it have to do with Hammer?

[Gulp](https://github.com/gulpjs/gulp "Gulp") allows you to livereload your theme as you develop.  As long as you install the [gulp-livereload](https://github.com/vohof/gulp-livereload "gulp-livereload") plugin, or the [gulp-browsersync](https://github.com/shakyShane/gulp-browser-sync "gulp-browsersync") plugin.  This allows for very fast iteration in theme development without the need for a static html site.

####Gulp claims that it is:

    ####Easy to use

    By preferring code over configuration, gulp keeps simple things simple and makes complex tasks manageable.

    ####Efficient

    By harnessing the power of node's streams you get fast builds that don't write intermediary files to disk.

    ####High Quality

    gulp's strict plugin guidelines assure plugins stay simple and work the way you expect.

    ####Easy to Learn

    With a minimal API surface, you can pick up gulp in no time. Your build works just like you envision it: a series of streaming pipes.

##Sounds good! How do I get started?

1. Install [Node](http://nodejs.org)
2. Follow the [Getting Started Guide](https://github.com/gulpjs/gulp/blob/master/docs/getting-started.md#getting-started "Getting Started Guide") over at [Gulp's](https://github.com/gulpjs/gulp "Gulp") Github page
3. Create a gulpfile in your theme with one of the examples below:
4. Win

####Gulpfile example 1:
Example includes gulp-sass, gulp-livereload, and gulp-autoprefixer.  Make sure to install those plugins first.

`npm install gulp-{plugin-name} --save-dev` in the root of your theme.

```javascript
var gulp = require('gulp'),
  sass = require('gulp-sass'),
  livereload = require('gulp-livereload'),
  prefix = require('gulp-autoprefixer');
  
// Compile Our Sass
gulp.task('sass', function() {
  gulp.src(
    ['scss/*.scss',
    'scss/**/*.scss'])
    .pipe(sass())
    .pipe(prefix("last 1 version", "> 1%", "ie 8", "ie 7", { cascade: true }))
    .pipe(gulp.dest('stylesheets'))
    .pipe(livereload());
});

gulp.task('reload', function () {
  gulp.src('views/**/*.html')
    .pipe(livereload());
});

gulp.task('watch', function () {
  gulp.watch(['**/*.html','**/*.yml'],['reload']);
  gulp.watch(
    ['scss/*.scss',
    'scss/**/*.scss'], 
    ['sass']);
});

gulp.task('default', ['sass','watch']);
```

####Gulpfile example 2:
Example includes gulp-sass, gulp-browsersync, and gulp-autoprefixer.  Make sure to install those plugins first.

`npm install gulp-{plugin-name} --save-dev` in the root of your theme.
```javascript
var gulp = require('gulp'),
  sass = require('gulp-sass'),
  browserSync = require('browser-sync'),
  prefix = require('gulp-autoprefixer');
  
// Compile Our Sass
gulp.task('sass', function() {
  gulp.src(
    ['scss/*.scss',
    'scss/**/*.scss'])
    .pipe(sass())
    .pipe(prefix("last 1 version", "> 1%", "ie 8", "ie 7", { cascade: true }))
    .pipe(gulp.dest('stylesheets'))
    .pipe(browserSync.reload({stream:true}));
});

gulp.task('reload', function () {
  gulp.src('views/**/*.html')
    .pipe(browserSync.reload({stream:true}));
});

gulp.task('browser-sync', function() {
    browserSync.init(null, {
      proxy: {
        host: "localhost",
        port: 2000
      }
    });
});

gulp.task('watch', function () {
  gulp.watch(['**/*.html','**/*.yml'],['reload']);
  gulp.watch(
    ['scss/*.scss',
    'scss/**/*.scss'], 
    ['sass']);
});

gulp.task('default', ['sass','watch']);
```