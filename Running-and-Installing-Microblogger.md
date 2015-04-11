Microblogger is designed to run on (Li|U)nix based machines. Please do not attempt to install it on Windows (Cygwin is untested) It will not work, nor is there any plan to add support for Windows servers.

Since installation varies between OS installations, we will try to keep these instructions current.

# Installing Dependencies

Microblogger requires a few Python packages to be installed. All of them can be installed using pip.

    pip install MicroblogCrawler python-dateutil Flask requests lxml

Note: `lxml` is very picky about installation. Make sure you have a working version of gcc (Apple's default (Yosemite) gcc won't work. Use Homebrew to install gcc-4.2).

# Installing Microblogger

1. To get started, clone the Microblogger repository into your `/var/www/{microblogger}/` directory. 
2. Then create a new Linux user account for Microblogger to run under. 
3. Next, add this `none /dev/shm tmpfs rw,nosuid,nodev,noexec 0 0` to `/etc/fstab`
4. Once that's done, make sure your user has permission to edit the root web directory and run `config.py`.The automated configuration will step you through the rest of the set up and most will be automatic.
5. Once the configuration is complete, restart apache `service httpd restart`. You should be good to go!

If you encounter any issues with installing or running Microblogger, let us know by filing an issue.
