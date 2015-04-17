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

***

__That's the story of /r/thebutton stats so far, however it is still developing so keep checking back for updates as they happen. Check out the other pages on this wiki, use the sidebar on the top-right.__