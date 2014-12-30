Microblogger is designed to run on *nix based machines. Please do not attempt to install it on Windows (Cygwin is untested) It will not work, nor is there any plan to add support for Windows servers.

Since installation varies between OS installations, we will try to keep these instructions current.

**Warning: Installation instructions are incomplete.**

# Installing Dependencies

Microblogger requires a few Python packages to be installed. All of them can be installed using pip.

    pip install MicroblogCrawler python-dateutil Flask requests lxml

Note: `lxml` is very picky about installation. Make sure you have a working version of gcc (Apple's default (Yosemite) gcc won't work. Use Homebrew to install gcc-4.2).

# Installing Microblogger

Hopefully one day installing Microblogger will be as easy as `pip install Microblogger` but today is not that day. As for now, clone the git repo and move it into your /var/www/microblog/ directory. Then run: 

    python microblogger.py

Hopefully that should do it. If you run into any problems, let us know by filing an Issue.
