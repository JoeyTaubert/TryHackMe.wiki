# Intro to Offensive Security

## Your First Hack

The goal of the first lesson is to expose hidden webpages using GoBuster. To do this, run:
<pre>
gobuster -u http://fakebank.com -w wordlist.txt dir  
</pre>

When analyzing the output, we can tell that there are some resources/webpages available to the public. We specifically are interested in **/bank-transfers**. We can navigate to this website and issue a funds transfer. 

The website should not be facing the public network, rather only the internal network. It should also require authentication to access the utility. The site is also using HTTP, while this is possibly just for ease, it is still worth mentioning that the web server should be configured for HTTPS.