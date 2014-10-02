##Getting Started with Grunt

Init `package.json` in your themes root by running and following the prompts:

`npm init`

Install grunt as a development dependency:

`npm install grunt --save-dev`

Create a basic Gruntfile.js in your themes root (this might be out of date when you read this, please reference [Grunt's Homepage](http://gruntjs.com/getting-started))

```javascript
module.exports = function(grunt) {

  // Project configuration.
  grunt.initConfig({
    pkg: grunt.file.readJSON('package.json'),
    uglify: {
      options: {
        banner: '/*! <%= pkg.name %> <%= grunt.template.today("yyyy-mm-dd") %> */\n'
      },
      build: {
        src: 'src/<%= pkg.name %>.js',
        dest: 'build/<%= pkg.name %>.min.js'
      }
    }
  });

  // Load the plugin that provides the "uglify" task.
  grunt.loadNpmTasks('grunt-contrib-uglify');

  // Default task(s).
  grunt.registerTask('default', ['uglify']);

};
```