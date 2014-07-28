### Using Basic Authentication:

```csharp
var http = new HttpClient();
http.Request.ForceBasicAuth = true;
http.Request.SetBasicAuthentication("username", "password");
http.Get("url");
```