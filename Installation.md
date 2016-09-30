# System requirements:
* Xcode
* git
* homebrew (or macports)
* python 2.7 (and lots of 3rd party python package)
* spimagine

Currently we only tested BobSeg on Mac computers. Please let us know in case you made it run on other OSes too! :)

# Step by step installation
This is a complete list of steps that should, given a freshly installed Mac, lead to a full installation of BobSeg and all its dependencies. If you computer already meets some requirements you might jump over corresponding sections.
_Hint:_ Steps 1-3 are also explained [here](https://www.moncefbelyamani.com/how-to-install-xcode-homebrew-git-rvm-ruby-on-mac/#snow-leopard) with more images that might guide you better through this mess.

## Step 1 - Install Xcode
* go [here](https://developer.apple.com/xcode) and click on the `Downlaod` button.
   * this might include creating an Apple Id.
* In case you do not run the latest Os X, you might be in trouble. Google for a way to install Xcode on your system.
   * Figure out your Os X version by clicking on the apple symbol in the menu bar and select `About this mac...`.
   * Usually [this page](https://developer.apple.com/download/more/?q=xcode) is what you are looking for.
   * Download the version of Xcode you need (google), downlaod and install it.
      * Depending on how old your Os X is you are likely to need to install the `Command Line Tools` which you'll find on the same page. Also downlaod + install them.
   * At some point you are don installing Xcode -- don't stop believing! ;)
   * To finish the installation start the app `Xcode`. After it started you can close it again.
   * Last thing to do in a terminal: `sudo gcc --version` -- you will have to type in your password and accept a license agreement.

## Step 2 - Install git
   * there are a million ways to do this. Maybe the easiest is to install git from [here](https://sourceforge.net/projects/git-osx-installer/files/).
   * if your Mac tells you you cannot install from unknown developer: go to System Preferences - Security & Privacy - and select 'Anywhere'.

## Step 3 (optional) - Install homebrew (or use `macports` if this is what you are using already)
* install homebrew as described below (or alternatively [here](http://brew.sh/index.html)).
* this installation happens in a terminal window (app: `Terminal`)
   * open terminal.
   * paste `/usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"` and hit enter
   * follow instructions (default setting are good if you do not know it better).
   * as instructed, also run `brew update --force` at the very end to fish this step.
   * Congratulation! You have now access to tons of useful stuff!
      * Mostly because you can, install the latest version of git by executing `brew install git`.

## Step 4 - Install python and friends (using the EPD Canopy distribution for convenience)
_Note:_ there is NO reason to use Canopy instead of python installed via brew or macports (or in any other way). In case you are not already to committed to another way of getting python I simply think Canopy removes some headaches you would otherwise most likely have... (Canopy is free for academic use!)

### Install Canopy
* go to [this page](https://store.enthought.com/accounts/login/?next=/licenses/academic/request/) and create an academic account.
* go to your mails and click on the activation link Enthought sent you after you registered.
* download Canopy from [here](https://store.enthought.com/downloads/#default).
* open the downloaded dmg and follow the installation instructions.
* start `Canopy.app` from within your `Applications` folder.
* remember the Canopy environment directory you set (the suggested default should be just fine and usually is something like `/Users/goldsteinlab/Library/Enthought/Canopy_64bit/`)
* after installation is complete Canopy will ask you: `Do you want to make Canopy your default Python environment?`.
   * Yes is recommended (by Canopy and me)
   * If you are a python geek and know what consequences it has to say 'no' here -- go ahead!  

### Install needed python packages from within Canopy
* If you start `Canopy` at least one window pops open. One of them contains a couple of buttons, one of which reads 'Package Manager'. Click on it!
* You will see that tons of packages are already installed. Some are missing. Look for them and click on 'Install'.
   * opencv (any 2.4.9 version will do)
   * pyqt
   * scikits-image

### Install nedded python packages that Canopy does not provide
**Tifffile**
* open a terminal and execute `pip install tifffile`.

**PyMaxflow**
* open a terminal and execute `pip install pymaxflow`.

### Install spimagine
Spimagine is a convenient and faaaast volume renderer for python. It also allows you to visualize 3d-rendered objects (given as meshes). BobSeg uses it to output results of the 3d(+t) pipelines.
* Go to Martin Weigert's GibHub page for [spimagine](https://github.com/maweigert/spimagine).
* There are installation instructions on that page, but you might just do this:
   * Open a terminal.
   * Past `pip install git+https://github.com/maweigert/spimagine@develop` and go for it!
      * This is the development branch of Spimagine that will give you the latest features.
Trouble shooting:
   * If you are on ancient systems (like Os X 10.6 (Snow Leopard) or such) you might get an error message while installing Spimagine. This is because Spimagine needs a C++ compiler that was released way after you system was. If updating your OS is not an option you can install a newer C++ compiler via homebrew:
      * Open a terminal.
      * `brew tap homebrew/versions`
      * `brew install --with-clang llvm`
      * wait... go for lunch... continue waiting... then redo `pip install git+https://github.com/maweigert/spimagine@develop`.
      * On Os X 10.6.4 also this did not work any more. In case this (or even older) is what you have you should update your Os X version.

At that point you are done!
Any trouble? Instructions broken? This happens from time to time... contact me (Florian Jug)!