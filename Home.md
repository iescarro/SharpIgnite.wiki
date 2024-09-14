# SharpIgnite

Getting Started with SharpIgnite

## Models

```c#
public class News : Model<News>
{
    public int Id { get; set; }
    public DateTime Date { get; set; }
    public string Content { get; set; }
}
```

### Create

```c#
var n = new News();
n.Date = DateTime.Now;
n.Content = "A very big news today!";
n.Save();
```

### Read

```c#
var news= News.Find(new { Id = 1 });
foreach (var n in news) {
    Console.WriteLine(n);
}

news = News.All();
foreach (var n in news) {
    Console.WriteLine(n);
}
```

```c#
news = News.Where(new { Category = "Science" })
    .OrderBy("Date", "DESC")
    .Result<News>();
```

```c#
news = News.Limit(3)
    .OrderBy("Date", "DESC")
    .Result<News>();
```

### Update

```c#
var n = News.Read(new { Id = 1 });
n.Content = "Updated news content";
n.Update();
```

### Delete

```c#
var n = News.Read(new { Id = 1 });
n.Delete();
```

### Overriding Naming Conventions

```c#
[Table("AdminNews")]
public class News : Model<News>
{
    [Column("NewsID")]
    public int Id { get; set; }
    public DateTime Date { get; set; }
    public string Content { get; set; }
}
```

## Views

## Controllers

## Other Components