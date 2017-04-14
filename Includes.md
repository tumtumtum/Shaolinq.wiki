# Including DataAccessObject properties

By default, accessing a property that is also a ```DataAccessObject``` will cause an additional ```SELECT``` query to the database. If you want to automatically include certain properties, Shoalinq will automatically perform the current joins. You can include chains of properties to any depth you like. Including a property at depth N will implicitly include properties at depth ```0 - N```.

## Examples

```csharp
var person = model.People.Include(c => c.BestFriend).First();

// Will not cause an additional query
Console.WriteLine(person.BestFriend.Name);
```

```csharp
var person = model.People.Include(c => c.BestFriend.BorrowedBook).ToList();

// Will not cause an additional query
Console.WriteLine(person.BestFriend.BorrowedBook.PublisherName);

```
```