You can make a HttpClient like this.

```csharp
var http = new HttpClient();
```

The empty constructor means that you will have to provide a url for each and every call (Get, Post, ...)

Or like this

```csharp
var http = new HttpClient("http://localhost");
```

Here we instantiated the client with a baseuri. For all the calls you make with this client the baseuri will be prefixed to your uri.

So this.

```csharp
var http = new HttpClient("http://localhost");
var result = http.Get("/trees");
```

is actually the same as writing.

```csharp
var http = new HttpClient("http://localhost");
var result = http.Get("http://localhost/trees");
```

The httpclient object contains the [Request](https://github.com/hhariri/EasyHttp/wiki/Request) and [Response](https://github.com/hhariri/EasyHttp/wiki/Response) object. You can set properties on those objects to control the request and response. 

The httpclient also contains the following http verbs which you can use.

* [Get](https://github.com/hhariri/EasyHttp/wiki/Get)
* [Post](https://github.com/hhariri/EasyHttp/wiki/Post)
* [Put](https://github.com/hhariri/EasyHttp/wiki/Put)
* [Patch](https://github.com/hhariri/EasyHttp/wiki/Patch)
* [Options](https://github.com/hhariri/EasyHttp/wiki/Options)
* [Head](https://github.com/hhariri/EasyHttp/wiki/Head)
* [Delete](https://github.com/hhariri/EasyHttp/wiki/Delete)