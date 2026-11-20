# Running io.js on Azure Websites

Published: 2015-01-12  
Canonical HTML: https://richorama.github.io/2015/01/12/iojs-on-azure-websites/

You can run io.js on Azure Websites easily by configuring Azure to use a custom Node version. This blog shows you how.

---

![io.js temporary logo](http://richorama.github.io/images/io.png)

## Download the io.js binary

io.js can be downloaded here: [https://iojs.org/download/](https://iojs.org/download/)

You just need the `iojs.exe` file itself which you can get from the nightly builds, for example:

[https://iojs.org/download/nightly/v1.0.0-nightly2015011284fa1f8c46/win-x64/](https://iojs.org/download/nightly/v1.0.0-nightly2015011284fa1f8c46/win-x64/)

Place this file in a `bin` directory.

## Configuring Azure

To tell Azure Websites that you want to use this version of Node, rather than the version supplied by Microsoft, add an `iisnode.yml` file with this line:

{% highlight yaml %}
nodeProcessCommandLine: "D:\home\site\wwwroot\bin\iojs.exe" --harmony
{% endhighlight %}

> Note: I've added the `--harmony` flag to enable generators.

## Create a Web Server

Now just create your node app in the usual way. To start with, you could write out the Node version over HTTP:

{% highlight js %}
var http = require('http');

var server = http.createServer(function(req, res){
	res.end(process.version)
});

server.listen(process.env.PORT || 8080);
{% endhighlight %}

## Deploy to Azure in the usual way

{% highlight text %}
$ git init
$ git add .
$ git commit -am "initial commit"
$ azure site create
$ git push azure master
{% endhighlight %}

> Note that your web server will run using this version of Node, but npm and other build steps will use the version supplied by Microsoft.

## Next steps

To make it easy, I have published an [example project](https://github.com/richorama/iojs-azure) on GitHub.

To make it even easier, I've added the '[Deploy to Azure](azure.microsoft.com/blog/2014/11/13/deploy-to-azure-button-for-azure-websites-2/)' button to get you going really quickly.

[![Deploy to Azure](http://azuredeploy.net/deploybutton.png)](https://azuredeploy.net/?repository=https://github.com/richorama/iojs-azure)
