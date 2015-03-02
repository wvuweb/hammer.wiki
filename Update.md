# Update yo stuff!

####THIS DOCUMENT HAS BEEN DEPRECIATED####
#####Please use [Hammer-VM](https://github.com/wvuweb/hammer-vm)#####

---

If you want the new hotness follow the instructions below.

##Mac OSX 

**Note** 

If you've recently upgraded to Yosemite, and are running into problems, there are some known issues.  

* Make sure all OSX updates have been applied, as well as Xcode updates.
* Uninstall the RVM ruby 1.9.3 and gemset `rvm uninstall gemset hammer && rvm uninstall ruby-1.9.3-p484`
* Reinstall ruby 1.9.3 `rvm install ruby-1.9.3-p484`
  * This may have it's own issues such as needing the flag `--with-gcc=clang` on the install command to get by the compile stage of json-1.8.1.
  * If you use [Homebrew](http://brew.sh/) you may have to run `brew doctor` and `brew update`. - *Do this at your own risk.*
* Run `cd ~/Sites/hammer && git pull && bundle install && hammer`.

**Otherwise**

![mac osx update view](http://i.imgur.com/fwqG6q8.png)

Kill your hammer process if currently running: `control + C`

Run `cd ~/Sites/hammer && git pull && bundle install && hammer`

**NOTE:** If you run into any other problems or errors, make sure to upgrade Xcode and all available OSX updates. 

Then make sure an open Xcode and [agree to their license agreement](https://qiita-image-store.s3.amazonaws.com/0/11852/e41d9f04-1bcc-46f6-878c-78016a24f601.png) if it pops up. Then re-run the command above.

![agree to their license agreement](https://qiita-image-store.s3.amazonaws.com/0/11852/e41d9f04-1bcc-46f6-878c-78016a24f601.png)

##Windows

![windows update view](http://i.imgur.com/rR0XaLZ.png)

Kill your hammer process if currently running by closing the command prompt window, and open a new command prompt (not to be confused with the hammer batch file).

Run each of the commands below **one** at a time
```
cd C:
cd /Users/{{user}}/Documents/hammer
git pull
bundle install
hammer
```

[![Upgrade Hammer](http://1.bp.blogspot.com/_2X596KHGyhM/TOqEPxZhCVI/AAAAAAAABII/LpBc-kTUgi0/s1600/mc-hammer.jpg)](https://www.youtube.com/watch?v=otCpCn0l4Wo)