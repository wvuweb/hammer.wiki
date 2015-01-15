###Mac OSX Installation####

**Prefer a video tutorial?** Yeah, we got that.

[![Hammer Install Video](http://img.youtube.com/vi/uVla-oQ_DLs/1.jpg)](http://www.youtube.com/watch?v=uVla-oQ_DLs)

[Hammer Install Video](http://www.youtube.com/watch?v=uVla-oQ_DLs)

---



1. If you don't already have one, go to `~/Sites/` and make a folder called `cleanslate_themes`. You can do this via OSX Finder or via the following command in Terminal:
    *  `cd ~/Sites/ && mkdir cleanslate_themes`
        * To use Hammer, **all the themes you want to test locally must reside in the `cleanslate_themes` folder**.
        * If you have miscellaneous CleanSlate themes in your `~/Sites/` directory, it would be best to re-`git clone` those themes into the `cleanslate_themes` folder.
1. Make sure you have Xcode and Command Line Tools Installed
    * [Download Xcode from the OSX App Store](https://developer.apple.com/xcode/downloads/)
    * If Xcode is already installed, be sure to open the app and agree to it's Terms & Conditions (this is required or you'll get an error in Terminal)
    * Go to Xcode > Preferences > Downloads and install "Command Line Tools". If you don't see it in the list, it should already be installed, otherwise open terminal and run `xcode-select --install` to install Command line tools
1. Install RVM: [Ruby Version Manager](http://rvm.io/ "Ruby Version Manager") via Terminal
    * **Note:** If you already have RVM installed due to a previous installation of [Mock Builder v2](https://github.com/wvuweb/mock_builder "Mock Builder"), skip to the next step.
    * `\curl -sSL https://get.rvm.io | bash -s stable`
    * Next, run: `source ~/.rvm/scripts/rvm`
        * Occasionally, RVM will ask you to run a few other commands. After installing, if it asks you to run other commands, please do so!
    * Next type `rvm requirements` and hit enter.
        * Installing RVM could take a while (30 minutes to 1.5 hours depending). Please be patient.
1. After RVM finishes installing, completely quit and reopen Terminal.
1. Clone the Hammer repo into your `~/Sites/` directory:
    * `cd ~/Sites/ && git clone https://github.com/wvuweb/hammer.git`
        * If you get `-bash: git: command not found` when you run `git clone`, go [install Git](http://git-scm.com/), then re-run the above command after quitting and reopening terminal.
1. Change directory to the root directory of hammer
    `cd ~/Sites/hammer/`
1. If RVM prompts you for a missing ruby install run the following: 
    * `rvm install 1.9.3-p484@hammer`
1. Install [Bundler](http://bundler.io/) if you don't already have it:
    * `gem install bundler`
        * If you get a "Permission denied" error of some sort, run `sudo gem install bundler` and enter your computer's password when prompted.
1. Once bundler has been installed, switch to Ruby v1.9.3 by typing the following in Terminal:
    * `rvm use ruby-1.9.3-p484`
1. Now run the following and accept all the prompts from Xcode (OSX Yosemite and later):
    * `xcode-select --install`
1. Then run 
    * `bundle install`
1. Next create a alias in your profile:
    * Use the following commands in Terminal to open .bash_profile `cd ~ && open -a TextEdit .bash_profile` or .profile `cd ~ && open -a TextEdit .profile` files (depending on which one you use). 
        * If you don't know which file you use, copy and paste the alias listed in the [bash config section](https://github.com/wvuweb/hammer/blob/master/README.md#bash-config) into **both** files (.bash_profile and .profile).
    * Copy and paste the alias listed in the [bash config section](https://github.com/wvuweb/hammer/blob/master/README.md#bash-config) into one or both of those files.
    * Save and quit TextEdit.
1. Completely quit Terminal. Then reopen Terminal and type `hammer`.
1. Visit `http://localhost:2000` in your browser. This will show you the root of Hammer.
1. In your `cleanslate_themes` folder, `git clone` the [code](https://stash.development.wvu.edu/projects/CST/repos/cleanslate-toolkit/browse) and [cleanslate-toolkit](https://stash.development.wvu.edu/projects/CST/repos/code/browse) themes.
    * `cd ~/Sites/cleanslate_themes`
    * `git clone https://stash.development.wvu.edu/scm/cst/code.git`
    * `git clone https://stash.development.wvu.edu/scm/cst/cleanslate-toolkit.git`
    * If you already have a CleanSlate theme in [Stash](https://stash.development.wvu.edu/projects/CST), go ahead and clone it too.
1. Refresh `http://localhost:2000` in your browser. You'll see your themes. Navigate to a page template to view it locally in your browser.
1. Congrats, you're up and running!

#### bash config

Copy and paste the following lines into your `.bash_profile` or `.profile`

```
# Hammer: https://github.com/wvuweb/hammer
function hammer {
  rvm use ruby-1.9.3-p484@hammer && cd ~/Sites/hammer/hammer/ && ruby hammer_server.rb $@;
}
```