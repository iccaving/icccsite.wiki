If you want to be able to build and deploy the site yourself look here, otherwise ignore.

##Installing Pelican
###Installing python
First make sure you have python 3. Python 2 will not work, it doesn't do unicode easily so I can't be bothered with it. If using the GUI installer, select custom install and ensure that 'add to path' is checked. Otherwise you will need to add the Python directory to your path manually.

###Virtualenv - recommended
Ensure you have virtualenv installed using pip (in the cmd terminal).

    pip install virtualenv

Navigate to the repo (cmd line or explorer) and run (double click) the install script

    win_install.bat

This will create a virtual env folder .env in the root of the repo (it won't be tracked). All of the required python packages will be installed here. Then to build the site (and incorporate any changes) you can run the build script:

    win_build.bat

To push the site to the union server (and therefore make it live) you will need at least sftp access (can be requested via a sysadmin form). I don't know of a good way to automatically do this on windows so use an ftp client of some sort. Maybe ask before doing this though.

Thats it!

###Without virtualenv:

Install Python as above. Pelican is a python based static site generator. Install it:

    pip install pelican

Install the Markdown package as that is what the trip reports should be written in:

    pip install Markdown

Install BeautifulSoup:

    pip install beautifulsoup4

Then to build the site run:

    pelican content -s publishconf.py

To push to server see above comment in virtualenv section.