As mentioned in the [About this Project]() section of the Wiki, Microblogger leverages the [Open Microblog]() standard for its backend data store. This means that anyone is permitted to read the backend data (given the user permits it). 

A user has 3 public files: Their timeline feed, blocks list, and follows list.

![Microblogger file layout](http://brianschrader.com/images/misc/open_microblog_images/mb_file_layout.PNG)

A user's main timeline feed is the public URL that is used as the gateway to their information. Both of the other files are accessible via public URLs found in the main feed.

![Microblogger file layout with public urls](http://brianschrader.com/images/misc/open_microblog_images/mb_file_layout_connections_urls.PNG)

Microblogger is a small web app that serves the feeds to the public and handles all of the posting to/viewing of the user's profile.

![Microblogger server structure](http://brianschrader.com/images/misc/open_microblog_images/mb_server_layout_a.PNG)

Instances of Microblogger can talk to each other by polling each other's URLs. A user need only enter a new person's url (i.e. follow them) and Microblogger will add that feed to it's list of new items to poll and aggregate.

![Multiple Microblogger servers](http://brianschrader.com/images/misc/open_microblog_images/mb_servers_talking.PNG)

The Microblogger app caches the results of the polling in a series of JSON stores, ready to be easily used when the user needs it. Additional information can be fetched on demand by polling the necessary URLs. The cache is updated often, and occasionally rebuilt entirely in order to reflect the changes in the user's desired information (i.e. other users adding or deleting posts from their timelines).