On 1st April 2015, the reddit admins published a blog post containing the following:

>reddit,

>When this post is 10 minutes old, a button and timer will become active at /r/thebutton.The timer will count down from 60 seconds. If the button is pressed the timer will reset to 60 seconds and continue counting down. Only users logged into accounts created before 2015-04-01 can press the button.

>You may only press the button once.

>We can’t tell you what to do from here on out. The choice is yours.

>*via [redditblog.com](http://www.redditblog.com/2015/04/the-button.html)*

And so, ten minutes later, the button appeared and started to tick down. With it amassing multiple clicks per second I immediately thought that it would be intriguing to see some statistics. However my first inspiration for actually attempting it myself came on April 2nd, when I stumbled upon [this site](http://button.mtsanderson.com/), at the time it contained only basic information and I thought "I can do better than this, why don't I give it a go?", and so I fired up my IDE and started writing the basis for the site using Flask and Python.

On April 3rd, after a few hours of coding, I had my first production copy of the site ready to release. With a modWSGI-enabled LAMP image pre-prepared, with a couple of tweaks I had the first version of the website online. I posted it to /r/thebutton which earned the site 380 users in this first day, a number which I thought was incredible at the time.

The following day, on April 4th, I posted to /r/thebutton again, showcasing the new features I had added, following requests from various users. The features included a lowest time reached and the number of clicks per second/minute/ten minute/hour. This received a fairly substantial number of upvotes, which managed to bring in around 4,500 users, and really motivated me to try and add features as fast as I could, as people were relying on the site and actively using it to get information on the button.

Over the next week, I continued to add features such as the flair breakdown, and the lowest time history. These proved popular and the site maintained a steady 5000 users per day. The only problem with developing the site is that I only had one server, so every time I wanted to try out a new feature, I had to test it on the production site, however I did go on to solve this as the site developed.

On April 10th, a week after releasing the site, a link to /r/thebutton stats was included in an [article](http://www.vox.com/2015/4/10/8383165/reddit-button-explained) about 'The Button' on Vox.com. This drove a huge amount of traffic to my site, with 8000 individual users having visited my site from the article.

As a result of this sustained increase in traffic, I decided to switch from an Apache backend, to an Nginx based system, using Gunicorn to power the site. By deploying a new Nginx server, I now had the ability to use the Apache server for development, or for proxying traffic to it with Nginx when I had to stop Gunicorn to push and test new features on the site. It meant that users on the website noticed no more interruption when I was adding new features or testing new technologies.

On Monday, April 13th, almost two weeks after the button went live and ten days after creating the site, the site and my name were mentioned in The Guardian's [article](http://www.theguardian.com/technology/2015/apr/13/what-is-the-button-reddit) on 'The Button', which again caused a sizeable spike in traffic to the site. However because of the migration to Nginx previously, the site remained stable with low loading times.

Over the weekend of 18/19th April, it was suggested that I create some form of notification system, I initially decided on relying on reddit PM's to inform users and created the backend to support it using PRAW, (un)subscriptions were handled by PMing the new bot "/u/TheButtonStatsBot" with a certain message. Then on the event of a milestone being reached, users would be notified one at a time every 2 seconds (to keep within reddit's api rate limits). This system worked well, for about a day.

When I checked how many users had subscribed to the reddit PM based service, I found almost 350 users on the list. This posed a problem as it would take 700 seconds to notify users (or 11 minutes), therefore if this list was to grow any more then it could result in the bot not being able post about new milestones (for example if multiple click milestones were acheived in relatively quick succession, while users were still being notified about the first milestone). To fix this I decided to direct users to an email based subscription service, this had many benefits as it both reduced the workload on my server, and I could send all the messages at once through an email provider which meant that all subscribers could be notified within seconds of a milestone occuring. Understandably however, not as many users wanted to give out their email address so over the lifetime of the button, only another 350 users subscribed to email alerts, bringing the total subscribed to 700. The milestone posts proved to be immensely popular, especially with key events such as new lows after a sustained period of 'stagnation', or for 100,000 increments.

On the 5th June, after pretty much leaving the site to run itself while I was focusing on exams, the button ended at 21:50:55 UTC, /u/TheButtonStatsBot automatically picked up on the button ending and had the stats posted on /r/thebutton within seconds. It immediately rose to the top of /r/thebutton and I manually added some extra statistics to the post to enrich it, as well as some extra links to the main [/r/thebutton stats](http://button.cstevens.me) site. Within an hour the website spiked to over 150 live users, and saw 20000 extra users visit the site over the weekend. My switchover to Nginx much earlier on in the life of the site meant that this spike was handled just fine, with loadtimes remaining at about 1/1.5 seconds.

A few days later, I switched the site over to a static page with accurate statistics generated from the official datasets, and that's where we leave /r/thebutton stats, along with /u/TheButtonStatsBot's final post on the top of [/r/thebutton](http://www.reddit.com/r/thebutton/).

---

__In no particular order, thanks to /u/lovethebacon, /u/outofbrain, /u/mncke, and /u/mjgcfb. The project wouldn't have been possible without any of you!__