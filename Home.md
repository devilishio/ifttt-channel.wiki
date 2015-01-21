Important: Disable IFFT's URL shortening (via settings menu) so that calls go directly to your webhook.

Stuff IFTTT sends us when activating the channel. We need to act like a Wordpress blog when responding:

```
POST /xmlrpc.php HTTP/1.1
Host: 128.XXX.XXX.XXX
Accept: */*
Accept-Encoding: gzip;q=1.0,deflate;q=0.6,identity;q=0.3
Connection: keep-alive
Content-Type: text/xml; charset=utf-8
User-Agent: IFTTT production
<?xml version="1.0" ?><methodCall><methodName>mt.supportedMethods</methodName><params><param><value><i4>0</i4></value></param></params></methodCall>

POST /xmlrpc.php HTTP/1.1
Host: 128.XXX.XXX.XXX
Accept: */*
Accept-Encoding: gzip;q=1.0,deflate;q=0.6,identity;q=0.3
Connection: keep-alive
Content-Type: text/xml; charset=utf-8
User-Agent: IFTTT production

<?xml version="1.0" ?><methodCall><methodName>metaWeblog.getRecentPosts</methodName><params><param><value><i4>0</i4></value></param><param><value><string>myuser</string></value></param><param><value><string>mypass</string></value></param><param><value><i4>1</i4></value></param></params></methodCall>
```

Curl this for testing response:

```
curl -v -X POST -H "Content-Type: text/xml" -d '<?xml version="1.0" ?><methodCall><methodName>mt.supportedMethods</methodName><params><param><value><i4>0</i4></value></param></params></methodCall>' http://localhost:1234/xmlrpc.php
```

What IFTTT sends when it tries to post a new blog entry
```
<?xml version="1.0" ?><methodCall><methodName>metaWeblog.newPost</methodName><params><param><value><string></string></value></param><param><value><string>myuser</string></value></param><param><value><string>mypass</string></value></param><param><value><struct><member><name>title</name><value><string>This is the title</string></value></member><member><name>description</name><value><string>This is the body content</string></value></member><member><name>categories</name><value><array><data><value><string>These are categories</string></value></data></array></value></member><member><name>mt_keywords</name><value><array><data><value><string>These are tags</string></value></data></array></value></member><member><name>post_status</name><value><string>publish</string></value></member></struct></value></param><param><value><boolean>1</boolean></value></param></params></methodCall>
```

Example of successful response:
```
<?xml version="1.0"?><methodResponse><params><param><value><string>19brp7hj6</string></value></param></params></methodResponse>
```