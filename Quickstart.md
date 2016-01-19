# Intro

Shaolinq is designed to enable fast, feature rich and database agnostic access via Linq. In addition to being able to query using Linq, Shaolinq allows Linq based batch deletes as well as single-trip object updates.

# Concepts

## Data Object Model

To get as close to real SQL as possible with Linq queries Shoalinq does not hide the underlying SQL database schema. Unlike other ORMs (EntityFramework etc), Shaolinq DataAccessObjects and DataAccessModels are intentionally not POCOs. They are defined with using abstract C# classes and attributes and map one-to-one the underlying SQL DDL. POCO object models, if they exist, should be mapped to the underlying DataAccessModel and should be considered to exist at a layer above the Shaolinq model.

# Defining your Data Access Model

A DataAccessModel defines the set of DataAccessObjects (database tables) that in your database. DataAccessObjects (tables) are defined by inheriting from the DataAccessObject class and DataAccessModels (databases) are defined by inheriting from the DataAccessModel class. For every DataAccessObject you define you should define a matching abstract readonly property on the DataAccessModel.

Properties (database columns) are declared on DataAccessObjects by creating an abstract read/write property decorated with the PersistedMember attribute.

```cs
[DataAccessObject]
public abstract class Person : DataAccessObject
{
    [PersistedMember]
    public abstract string Name { get; set; }
}

[DataAccessModel]
public abstract class ExampleDataAccessModel : DataAccessModel
{
    [DataAccessObjects]
    public abstract DataAccessObjects<Person> People { get; }
}
```