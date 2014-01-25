As YOURLS is expected to be run privately, it doesn't really have any spam protection. So, if you run a page accessible to everyone, it's very likely to quickly get discovered by automated spammers and be _abused_. This is what happened before I implemented anti-spam measures on [kwl.me](http://kwl.me/).

![Spam demo](http://tomslominski.net/wp-content/uploads/2014/01/spam-image.png)

Yup. That's over two million spam URLs that were created before my sys admin alerted me to the issue! So it's essential block this.

## reCAPTCHA

Since version 1.6 Infinity Squared includes support for reCAPTCHA by default as long as you enter your [API keys](https://www.google.com/recaptcha/admin) into your config.php file. This is a good way of preventing spam, but if you experience any problems with it you can install some additional YOURLS plugins.

## Plugins

There are a few of them about, listed on the [YOURLS Plugin List](https://github.com/YOURLS/YOURLS/wiki/Plugin-List) page:
* [AbuseDesk for YOURLS](http://blog.yourls.org/2011/04/yourls-abuse-anti-spam-plugins/)
* [Antispam](https://github.com/YOURLS/antispam)
* [Phishtank](http://blog.yourls.org/2011/04/yourls-abuse-anti-spam-plugins/)
* [Virustotal for YOURLS](http://pastie.org/1833229)