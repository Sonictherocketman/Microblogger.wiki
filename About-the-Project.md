# A Quick Introduction

You can think of Microblogger as a substitute for Twitter, because basically that's what it is. I know, you're thinking, "What's different about it then? Twitter is already a thing." Well, the technical details about how Microblogger works makes it *like Twitter* but with some very key differences. Mostly these differences have to do with the control you have over your own data.

Twitter (the service), as we all know, is hosted by Twitter, Inc. You register an account through them, you visit their official website and, barring any 3rd party Twitter apps, you use their mobile app. They provide all of this, and you put your content on their service. In short, Twitter is in control. If Twitter decides to [change how it does things][ms], or [put ads in your timeline][ads] then users really have no choice but to go along with that decision. Also, if Twitter were to die, your posts die with it.

[ms]: http://mashable.com/2014/08/20/twitter-timeline-changes-confirmed/
[ads]: https://blog.twitter.com/2013/introducing-keyword-targeting-in-timelines

Microblogger is different. How? Microblogger is not a central service, owned by one company; it is a piece of software that you run on your personal server that acts as your portal to the world of microblogging. Sign in, and your profile is set up and ready to go. You have a public profile that you can post to, you can follow other users running their own versions of Microblogger[*][or eq], and you can talk to anyone who follows you, or message those who don't. The key difference is that there is no central point of failure. You can shut off your server, and the rest of the world stays up and running. No one can put ads in your timeline, and no one can rearrange your timeline because you control it. Your timeline is yours.

[or eq]: http://openmicroblog.com

How does Microblogger accomplish this? The quick/short version is that Microblogger leverages the [Open Microblog Standard][om] (a simple XML format) to present its data to the outside world. Anyone running Microblogger can follow you and you can follow them. All your data is on your server. Others can make copies, but only you have the original, and only you can change it.

[om]: http://openmicroblog.com
 
# The Nitty Gritty Details

{{ coming soon }}