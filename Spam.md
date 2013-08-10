As YOURLS is expected to be run privately, it doesn't really have any spam protection. So, if you run a page accessible to everyone, it's very likely to quickly get discovered by automated spammers and be _abused_. This is what happened before I implemented anti-spam measures on [kwl.me](http://kwl.me/).

![Spam demo](http://kwl.me/ss/spam-image.png)

Yup. That's over two million spam URLs that were created before my sys admin alerted me to the issue! So it's essential block this.

## Plugins

The easiest way to do this are plugins. There are a few of them about, listed on the (YOURLS Plugin List)[https://github.com/YOURLS/YOURLS/wiki/Plugin-List] page:
*** (AbuseDesk for YOURLS)[http://blog.yourls.org/2011/04/yourls-abuse-anti-spam-plugins/]**
* (Antispam)[https://github.com/YOURLS/antispam]
*** (Phishtank][http://blog.yourls.org/2011/04/yourls-abuse-anti-spam-plugins/]**
* (Virustotal for YOURLS)[http://pastie.org/1833229]

I've highlighted the ones which I use and they do the job well. However, if they don't do so well for you, then you can always add more or replace them.