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
var result = htpp.Get("/trees");
```

is actually the same as writing.

```csharp
var http = new HttpClient("http://localhost);
var result = htpp.Get("http://localhost/trees");
```