To upload a file to a resource on your webserver you can use the PutFile method of the HttpClient object.

For this you need to pass the uri of where you want the file to go. The path of the local file. and the contentype you are uploading, all strings.

```csharp
var httpClient = new HttpClient();
var imageFile = Path.Combine("Helpers", "test.jpg");
httpClient.PutFile(string.Format("{0}/fileupload/test.jpg", "http://localhost:16000"), imageFile, "image/jpeg");
```