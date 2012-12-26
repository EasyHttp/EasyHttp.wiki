You can post to a service using the post method and using static, anonymous or dynamic objects.

Leys yake our Tree as an example.

Our tree object looks like this.

```csharp
public class Tree
{
   public int Id { get; set ; }
   public string Genus { get; set; }
}
```

```csharp
var tree = new Tree(); 
tree.Id = 1; 
tree.Genus = "Fagus";
var http = new HttpClient();
http.Post("url", tree, HttpContentTypes.ApplicationJson);
```

