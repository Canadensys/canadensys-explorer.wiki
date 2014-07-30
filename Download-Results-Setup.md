The Explorer allows to download the result of a query as DarwinCore Archive.
To enable this feature in your installation you will need follow these steps.

* Create a folder on your filesystem to keep the generated content. The system user running Tomcat must have write access in this folder.
* You need to configure your Apache server to serve your download files directly and bypass Tomcat.
* Have access to a SMTP server to send emails.
* Fill the explorer configuration accordingly.

## Configuring Apache
You should already have an entry in your Apache configuration to proxy the requests to Tomcat.
```config
<VirtualHost *:80>
...
#let apache serve directly our download files
...
ServerName my.cooldomain.net
Alias /downloads /var/www/myexplorerdata/downloads
...
#tell the proxy to ignore /downloads
ProxyPass /downloads/ !
```

## Download Results related configuration
### `email.hashAddress`
Should a hash of the email be stored in the database or the email in plain text?
### `email.salt`
If you choose to store a hash, your can optionally give a [salt](https://en.wikipedia.org/wiki/Salt_(cryptography)) to ensure secure store of the email address. Those addresses are used for statistical reason so we mainly want to know all downloads asked by the same address without knowing the address itself. Note that once you choose your salt, you must keep the same in order to compare with previous download entries.
### `searchServiceConfig.generatedContentFolder`
Folder in which generated content (download) should be stored. This should match what is used in the Apache configuration but it could be a subfolder. In our example it would be `/var/www/myexplorerdata/downloads/`.
### `searchServiceConfig.publicDownloadURL`
Public facing URL allowing to access a generated content. This should be the full URL matching what is used in the Apache configuration. In our example it would be `http://my.cooldomain.net/downloads/`.
### `searchServiceConfig.emailFrom`
Email address to used as `From:` in the email.
### `email.templateFolder`
Optional, overwrite the location of the Freemaker templates used for generating the emails. This is useful if you want to have your own templates.