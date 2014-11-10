##Get Grunting with Grunt

This example is limited.  If you prefer grunt, and want to extend this documentation let us know.

1. Install [NodeJS](http://nodejs.org)
2. Then initialize `package.json` in your themes root with the following command:

    `npm init`

3. Follow the prompts and fill out the appropriate information.

4. Install grunt as a development dependency:

    `npm install grunt --save-dev`

5. Create a basic `Gruntfile.js` in your themes root (this might be out of date when you read this, please reference [Grunt's Homepage](http://gruntjs.com/getting-started))


    In the following `Gruntfile.js`, project metadata is imported into the Grunt config from the project's `package.json` file and the `grunt-contrib-uglify` plugin's uglify task is configured to minify a source file and generate a banner comment dynamically using that metadata. When grunt is run on the command line, the uglify task will be run by default.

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