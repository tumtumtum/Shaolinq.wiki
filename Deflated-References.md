# Deflated References

Deflated References are a powerful and unique feature of Shaolinq. Their features include:

- Ability to update objects in a single trip to the database (no read-first required)
- Access primary keys of related objects in an object-oriented fashion without requiring an extra query 
- Set relationships without requiring any extra queries
- Automatically "inflates" when a non-primary key property is referenced

## Create a deflated reference

You can create a deflated reference by using the `GetReference` method available on `DataAccessObjects` and `RelatedDataAccessObjects` objects.

```csharp
var book = model.Books.GetReference(bookId);
````

If you're using a composite primary key you can pass in an anonymous type

```cs
var book = model.BookLocation.GetReference(new { BookId = bookId, LocationId = location Id });
```

## Object Inflation

All properties except primary keys on deflated references a write-only until they've been written to once. If you try to read a non-primary key property the entire object will be implicitly _Inflated_.

```csharp
var book = model.Books.GetReference(bookId);
var s = book.Title; // Implicit inflation on access to non-PrimaryKey
```
SQL:
```sql
SELECT T1.Id, T1.Title FROM Book as T1;
```

You can also explicitly inflate an object by calling the `Inflate` extension method on `DataAccessObject`.

```csharp
var book = model.Books.GetReference(bookId);
var s = book.Inflate(); // SQL
```
SQL:
```sql
SELECT T1.Id, T1.Title FROM Book as T1;
```

Because Shaolinq maintains object identity within a single transaction, querying for the same object will cause the original reference to be inflated.

```csharp
var book = model.Books.GetReference(bookId);
var sameBook = model.Books.Single(c => c.Id == bookId);
Assert.IsTrue(object.ReferenceEquals(book, sameBook)); 
````
SQL:
```sql
SELECT T1.Id, T1.Title FROM Book as T1;
```

## Updating an object in a single trip

Because deflated references look exactly like normal objects and can be written to, it's easy to do a single-trip update to an object if you know its primary key.

```csharp
using (var scope = new DataAccessScope)
{
    var book = model.Books.GetReference(bookId);
    book.Title = "Hello";
    scope.Complete();
}
```
SQL:
```sql
UPDATE Book SET T1.Title="Hello" WHERE Book.Id = bookId;
```
