If you want to be able to build and deploy the site yourself look here, otherwise ignore.
##Installing Pelican
First make sure you have python 3. Python 2 will not work, it doesn't do unicode easily so I can't be bothered with it. If you like you can install virtualenv and then everything is set up in the env/ folder. You can then also use the publish.sh script. Otherwise:

Pelican is a python based static site generator. Install it:

    pip install pelican

Note that `python -m pip install pelican` might be necessary depending on your `PATH`.

Install the Markdown package as that is what the trip reports should be written in:

    pip install Markdown

Install BeautifulSoup:

    pip install beautifulsoup4

Firstly run:

    pelican content -s publishconf.py

This will build the site and output it to the output folder. To push the site to the union server (and therefore make it live) you will need at least sftp access (can be requested via a sysadmin form). You need to get the contents of the output folder into the /home/www/htdocs/rcc/caving/ folder. If you have ssh access (requested by emailing the sysadmin) then you can run:

    rsync -avz -e "ssh -p 10022" --chmod=ug+rwx,o-wx,o+r output/ username@dougal.union.ic.ac.uk:/home/www/htdocs/rcc/caving

The 'avz' are archive (push the files with all their attributes), verbose (tell us what's going on), and compress (make it smaller for transfer) respectively. The "ssh -p 10022" is an alternative port that gets round the IC vpn. If you have access to the vpn then you can log into that and omit that bit of the command. --chmod.... sets the permissons correctly.

Note that the easiest way to do this on Windows involves Cygwin, and so is not easy by any stretch of the imagination.

###Virtual environments are your friend
Don't mess up your beautiful clean python install by installing all of that ^ crap. Just use the virtualenv helpfully placed in the repo for you.

To switch to it and get python3, pelican, markdown, bs4 etc on your path:

     source env/bin/activate

Now building the site should just work. And to get out of the virtualenv:

     deactivate

Don't pip install or anything like that while in the virtualenv unless you know what you're doing.