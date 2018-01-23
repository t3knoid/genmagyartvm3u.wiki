# Why This App?
I wanted to be able to play live Hungarian TV channels in Kodi. [Mediaklikk](https://www.mediaklikk.hu) has several live TV feeds that I was interested in. My ultimate goal is to write a Kodi IPTV plugin. However, in the interest of time, I simply want to generate the m3u playlist and play it using Kodi's IPTV PVR add-on. 

# Goals
In order to achieve this simple goal, I have to do the following:

1. Find the TV video streams that I want to watch.
2. Automatically generate the m3u file from the video streams I found.
3. Host the m3u file online for free.

# Finding Video Streams
To find video streams, Google Chrome's Developer tools came in handy. I used the network panel to find the video feed and the page that the video stream was getting generated from. I suggest you play around with this handy tool. The [VLC media player](https://www.videolan.org/vlc/index.html) also came in handy verifying the feeds I found.

# Scraping the Video Streams
Once I found the web page that generated the video stream. It was only a matter of parsing the page to find the link to the video. One thing to note, the URL feeds are generated dynamically so I cant simply host a static m3u page. For that I used a bit of Python to parse the feeds and generate an m3u playlist.

# The App
When I was researching on how to get the video feeds I used my minimal Python skills to create the code that generated the page. However, I know I needed an application and platform to run this on. I have an interest in learning Django for other projects I have in mind. I've read it's [tutorial](https://docs.djangoproject.com/en/2.0/intro/tutorial01/) and it seemed really simple to me to get up and running. 

# Heroku
What's left is to find service to host app for free. My first instinct was to use my free AWS account. After about an hour in AWS, I decided it was too much effort for this tiny app. Then came [Heroku](https://devcenter.heroku.com/articles/getting-started-with-python#introduction) on my search results. Heroku was so easy to use I was able to get my application running in no time. Here are the commands to use if you want to try deploying this in Heroku:

`git clone https://github.com/t3knoid/genmagyartvm3u.git`

`cd genmagyartvm3u`

`heroku create`

`heroku buildpacks:set heroku:/python`

`heroku config:set DISABLE_COLLECTSTATIC=1`

`git push heroku master`

`heroku ps:scale web=1`

The app is currently running in https://evening-stream-44213.herokuapp.com/m2tv/.
