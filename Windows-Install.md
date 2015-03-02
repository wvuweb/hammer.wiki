###Windows Installation

####THIS DOCUMENT HAS BEEN DEPRECIATED####
#####Please use [Hammer-VM](https://github.com/wvuweb/hammer-vm)#####

---
***WARNING THIS IS SUPER ALPHA PROCEED WITH CAUTION***

This install assumes no other version of ruby installed on your system.

1. Install ruby via RubyInstaller
  
  Install Ruby 1.9.3-p545 using a [RubyInstaller](http://rubyinstaller.org/downloads/) then run the above command to 
  
      [Installer Options to check]

      Allow ruby executables to you PATH

      Associate .rb and .rbw files with this Ruby installation
  
      **Make Sure to close and reopen command prompt**
  
  You also need to install the [Ruby 1.9.3 Development Kit](http://rubyinstaller.org/downloads/) this package allows you to install some of the gems required by Hammer
  
  Direct link to the executable [Ruby 1.9.3 devkit](https://github.com/downloads/oneclick/rubyinstaller/DevKit-tdm-32-4.5.2-20111229-1559-sfx.exe) The above link is to the webpage with a list of download links.
    
  After you download the devkit follow instructions on: https://github.com/oneclick/rubyinstaller/wiki/Development-Kit
  
      Extract downloaded file to a directory
      
      open command prompt and cd into the extracted location then run:
      
      `ruby dk.rb init`
      
      then
      
      `ruby dk.rb install`
      
      **Make Sure to close and reopen command prompt**

2.  Confirm the ruby version 

    `ruby -v` to confirm active ruby version

3. Clone the repo into your C:/Users/{{user}}/Documents/ directory

    Depending how you have installed git this may need to be done from the GitBash application.

    `git clone https://github.com/wvuweb/hammer.git`

4. Change directory into hammer and bundle install

    Open command prompt and enter change directory into the hammer directory:

    `cd C:/Users/{{user}}/Documents/hammer`
    
    then
    
    `gem install bundler`
    
    then enter
    
    `bundle install`
    
    If you receive errors, please "COPY" them and put them in a [new issue](https://github.com/wvuweb/hammer/issues) on this github project.

5. Create a hammer.bat file in C:/Users/{{user}}/Documents/ root

    copy the following into hammer.bat
    
    ```
    @echo off
    echo Loading Hammer...
    c:
    cd \{{directory-to-hammer-parent}}\hammer\hammer
    set /P theme=Start Hammer with Theme: %=%
    ruby hammer_server.rb c:\{{directory-to-cleanslate-themes-parent}}\cleanslate_themes\%theme%
    ```

    replace {{directory-to-hammer-parent}} with the path to the parent folder of hammer
    
    example (\Users\steve\Documents\hammer\hammer)
    
    replace {{directory-to-cleanslate-themes}} witht the path to the parent folder of cleanslate_themes
    
    example (c:\Users\steve\Documents)


6. Load a command prompt

    `cd C:/Users/{{user}}/Documents`
    
    then
    
    `hammer.bat`

    You may get a prompt to allow access for ruby.  Please allow it.



## Installation version 2.

***Work in progress***

* Use Powershell
* Use [Chocolatey](http://chocolatey.org/) package manager 
* Install git with choco install
* Install ruby 1.9.3 with choco install
* Install ruby-dev-kit with choco install
* Install ansicon with choco install
* Allow alias of hammer command in powershell.