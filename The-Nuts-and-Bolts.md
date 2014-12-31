Let's get into the nitty gritty of how the project works. I assume this page will change very frequently and the code probably more so. Some of the information in this guide could be a little out of date, but the overall concepts should hold.

# Sections

- Structure
- Startup
- The Crawler
- The Web-Api Server
- The Feed Managers
- Utilities
    - CacheManager
    - SettingsManager
    - util
- The Backend Data Store
- Front-End Development

# Structure

Microblogger is broken down into 6 parts:

1. The web-api server which handles all incoming website and JSON API requests. At time of writing, all of the web-api code is contained in `microblogger.py` though the JSON APIs may soon be broken out into their own file.
2. The crawler, a subclass of the `microblogcrawler` project. The crawler runs in the backgroud and constantly polls the user's follow list for new posts. More on that in the later sections.
3. The feed managers: `feedgenerator`, `feedupdater`, feedreader`. These scripts handle manipulating and reading from the user's backend data store. They can read from or update the feeds to make changes desired by the user.
4. Various utility classes such as `util`, `settingsmanager`, `cachemanager`. These handle various application functions and file I/O. Files like `settingsmanager` do have other files associated with them that they manage, but they're completely handled by their manager.
5. The user's data. These are managed, as mentioned, by the feed managers. There are 3 files: `feed.xml`, `blocks.xml` and `follows.xml`. These feeds are public (unless otherwise specified) and contain the user's entire profile, timeline, blocks list, follows list, and metadata.
6. Last but not least is the front-end. These are files contained in `templates/` and `static/`. Those directories contain the various javascript, css and HTML templates used for the front-end.

# Startup

When launched the app creates any needed caches or settings files (if they don't exist already). It then creates 2 crawlers, one for background crawling to discover new posts and update the cache, and one for on demand requests such as loading a single remote user's profile or searching for specific posts. The on demand crawler is left stopped until needed where as the main crawler is given a list of user profile links (including the main user's link) and run on a background thread.

# The Crawler

Microblogger has 2 crawlers, as mentioned previously, a main crawler, and an on demand crawler. Both are contained in the `crawler/crawler` module. They are basic subclasses of the `microblogcrawler` project, a sister project to this one. Bugs in the crawler should be reported to the microblogcrawler project. For more detailed information on how the crawler does its work, see the `microblogcrawler` documentation. 

Overall the main crawler serves one purpose. It should add any new items to the cache, and constantly update the crawler's list of links with the user's following list.

The on demand crawler, on the other hand, provides a single call for fetching data from a given set of links, then blocking execution until all data from those links is returned. This is useful for fetching an entire profile of a remote user or searching for a certain post by a given user. 

# The Web-Api Server

Running on Flask, the Web-Api server is broken up into 2 parts that are pretty easily guessed: the website funtions and the API functions. When complete, these sections will handle all of the web based interaction that a user has with the system. The website allows users to interact with all of the functionality provided in the app. 

In the near future, the API section of the server will accomidate requests from the main user that will allow them to connect, or develop 3rd party applications for viewing and interacting with their microblog. All of the functionality in the app will be possible through the APIs. 

# The Feed Managers

The feed managers jobs are pretty simple. They handle everything to do with reading from and updating the main user's XML feeds. There are 3 feed managers, all with their own share of the work.

## Feed Generator

The job of the feed generator is, as you'd guess, to generate the raw XML feeds should they need to be. Upon creation of a new user, the `feedgenerator` is called to make sure everything is in order for the other 2 managers to do their work. At time of writing, the `feedgenerator` also does work relating to updating the feed with information available at generation-time. This may change, however.

## Feed Reader

If you had any trouble guessing what this module does, let me tell you: it reads the user's feed information. This manager is used for fetching data about the main user (i.e. username, following count, reply_to data, recent statuses, etc). A lot of the work that this manager does may seem similar to what the on demand crawler does. Although the on demand crawler could technically do all of these things, having the `feedreader` do it eliminates network lag and the server pings itself for
local data.

## Feed Updater

This module, yup, updates the user's feed. Anything from writing a new status, changing the username, adding a new person to follow and more is all handled by this module. 

# Utilities

{{ Coming Soon }}

## CacheManager

{{ Coming Soon }}

## SettingsManager

{{ Coming Soon }}

# The Backend Data Store

{{ Coming Soon }}

For now, see [the Open Microblog Standard](http://openmicroblog.com) and the [About page of the wiki](https://github.com/Sonictherocketman/Microblogger/wiki/About-the-Project)

# Frontend Developement

{{ Coming Soon }}

