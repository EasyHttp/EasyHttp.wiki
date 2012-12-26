You can putto a service using the Putmethod and using static, anonymous or dynamic objects.

Lets take our Tree as an example.

Our tree object looks like this.

```csharp
public class Tree
{
   public int Id { get; set ; }
   public string Genus { get; set; }
}
```

Now we can put object to our service like this.

```csharp
var tree = new Tree(); 
tree.Id = 1; 
tree.Genus = "Fagus";
var http = new HttpClient();
http.Put("url", tree, HttpContentTypes.ApplicationJson);
```

Or we can do it with an anonymous object like this.

```csharp
var http = new HttpClient();
http.Put("url", new{Id=1, Genus="Fagus"}, HttpContentTypes.ApplicationJson);
```

or you can Put a dynamic type.

```csharp
var tree = new ExpandoObject(); 
tree.Id = 1; 
tree.Genus = "Fagus";
var http = new HttpClient();
http.Put("url", tree, HttpContentTypes.ApplicationJson);
```

You can choose the contenttype.