# Hammer Time!


Advanced Topics:

Gulp:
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


