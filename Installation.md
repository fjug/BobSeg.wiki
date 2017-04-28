These instructions are written for MacOS.
If you know Linux a bit they will help you to install BobSeg there too.
Please let us know in case you made it run on other OSes too -- thanks!

# System requirements (stuff we are about to install):
* Xcode
* git
* homebrew (for installing python2.7 and tons of modules for it)
* spimagine (if you are interested in the 3d stuff BobSeg can do)

# Step by step installation
This is a complete list of steps that should, given a freshly installed Mac, lead to a full installation of BobSeg and all its dependencies. If you computer already meets some requirements you might jump over corresponding sections.
_Hint:_ Steps 1-3 are also explained [here](https://www.moncefbelyamani.com/how-to-install-xcode-homebrew-git-rvm-ruby-on-mac/#snow-leopard) with more images that might guide you better through this mess.

## Step 1 - Install Xcode
* Check if you have Xcode installed, e.g. by typing 'Xcode' into Spotlight.
* Go [here](https://developer.apple.com/xcode) and click on the `Downlaod` button.
   * This might mean that you'll have to create an Apple Id -- no way around!
* It worked? Great, go to Step 2. Didn't? Keep on reading and... good luck! ;)
* In case you do not run the latest Os X, you might be in trouble. Google for a way to install Xcode on your system.
   * Figure out your Os X version by clicking on the apple symbol in the menu bar and select `About this mac...`.
   * Usually [this page](https://developer.apple.com/download/more/?q=xcode) is what you are looking for.
   * Download the version of Xcode you need (google), downlaod and install it.
      * Depending on how old your Os X is you are likely to need to install the `Command Line Tools` which you'll find on the same page. Also downlaod + install them.
   * At some point you are don installing Xcode -- don't stop believing! ;)
   * To finish the installation start the app `Xcode`. After it started you can close it again.
   * Last thing to do in a terminal: `sudo gcc --version` -- you will have to type in your password and accept a license agreement.

## Step 2 - Install homebrew
* Note: if you are using macports you might want to use it instead of homebrew. If you don't know what I'm talking about -- ignore this note!
* Install homebrew as described below (or alternatively as described [here](http://brew.sh/index.html)).
   * Open a terminal.
   * paste `/usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"` and hit enter
   * follow instructions (default setting are good if you do not know it better).
   * as instructed, also run `brew update --force` at the very end to fish this step.
   * Congratulation! You have now access to tons of useful stuff!
      * Mostly because you can, install the latest version of git by executing `brew install git`.

## Step 3 - Install git
   * Open a Terminal and type `git` plus hit enter. If you read something like 'command not found' please read on, otherwise go to Step 3.
   * There are a million ways to installing git. I'll give you two:
      * Use your awesome new homebrew installation. In a terminal say `brew install git`
      * You might also install git from [here](https://sourceforge.net/projects/git-osx-installer/files/).
         * if your Mac tells you you cannot install from unknown developer: go to System Preferences - Security & Privacy - and select 'Anywhere'.

## Step 4 - Install python and friends
_Note:_ there is NO reason to use Canopy instead of python installed via brew or macports (or in any other way). Still I explained how to use Canopy somewhere below... my suggestion still is to use hombrew to install python and its packages.

### 4.1 SUGGESTED WAY: installing python and friends via homebrew
The following sequence of commands might work. If they do for you, please let me know so I can make the last sentence more definitive. (And in case it does not just work it would be great to know what the problem was for you... thanks!)
```
brew tap homebrew/science
brew install clinfo
brew install python

pip install ipython
pip install jupyter
pip install numpy
pip install scipy
pip install matplotlib
pip install scikit-image

brew install pyqt5 --with-python --without-python3
brew install opencv
```

Now you must make sure that the python we just installed via `brew` is the one you would use by default.
Type `which python` in **a newly opened terminal window**.
In case it says '/usr/local/bin/python' you are done -- this is the python we installed above.
Otherwise you'll need to edit a file called '.bash_profile' located in your home directory.
```
cd
nano .bash_profile
```
The first line just makes sure you are in your home directory. The second one opens the file or creates one of you do not already have it. Add the following line to it or edit the line that starts like the one below:
```
export PATH='/usr/local/bin:$PATH'
```
Every time you open a new terminal window this file will be executed and the terminal will know where to look for programs first. Close your terminal and reopen it. Now try `which python` again and it should find the right one. Yay!

### 4.2 ALTERNATIVE: installing Canopy for you python stuff
   * go to [this page](https://store.enthought.com/accounts/login/?next=/licenses/academic/request/) and create an academic account.
   * go to your mails and click on the activation link Enthought sent you after you registered.
   * download Canopy from [here](https://store.enthought.com/downloads/#default).
   * open the downloaded dmg and follow the installation instructions.
   * start `Canopy.app` from within your `Applications` folder.
   * remember the Canopy environment directory you set (the suggested default should be just fine and usually is something like `/Users/goldsteinlab/Library/Enthought/Canopy_64bit/`)
   * after installation is complete Canopy will ask you: `Do you want to make Canopy your default Python environment?`.
      * Yes is recommended (by Canopy and me)
      * If you are a python geek and know what consequences it has to say 'no' here -- go ahead!  

   * **Install needed python packages from within Canopy**
      * If you start `Canopy` at least one window pops open. One of them contains a couple of buttons, one of which reads 'Package Manager'. Click on it!
      * You will see that tons of packages are already installed. Some are missing. Look for them and click on 'Install'.
         * opencv (any 2.4.9 version will do)
         * pyqt
         * scikits-image

### 4.3 Install additional python packages via pip (works independent of you using homebrew or Canopy above)
**Tifffile**: `pip install tifffile`
**PyMaxflow**: `pip install pymaxflow`

### 4.4 Install spimagine
Spimagine is a convenient and faaaast volume renderer for python. It also allows you to visualize 3d-rendered objects (given as meshes). BobSeg uses it to output results of the 3d(+t) pipelines.
* Go to Martin Weigert's GibHub page for [spimagine](https://github.com/maweigert/spimagine).
* There are installation instructions on that page, but you might just do this:
   * Open a terminal.
   * Cut and paste `pip install git+https://github.com/maweigert/spimagine@develop` into it and hit enter!
      * _Note:_ This is the development branch of Spimagine that will give you the latest features.

## 5 You are done!
At that point you are **done!**
Any trouble? Instructions broken? This happens from time to time... contact me (Florian Jug)!

In order to use BobSeg, look out for the wiki page describing that!