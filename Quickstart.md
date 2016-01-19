# Intro

Shaolinq is designed to enable fast, feature rich and database agnostic access via Linq. In addition to being able to query using Linq, Shaolinq allows Linq based batch deletes as well as single-trip object updates.

# Concepts

## Data Object Model

To get as close to real SQL as possible with Linq queries Shoalinq does not hide the underlying SQL database schema. Unlike other ORMs (EntityFramework etc), Shaolinq DataAccessObjects and DataAccessModels are intentionally not POCOs. They are defined with using abstract C# classes and attributes and map one-to-one the underlying SQL DDL. POCO object models, if they exist, should be mapped to the underlying DataAccessModel and should be considered to exist at a layer above the Shaolinq model.

# Defining your Data Access Model

A DataAccessModel defines the set of DataAccessObjects (tables) that in your database. You can define your DataAccessModel by inheriting from the DataAccessModel class.

```cs
[DataAccessModel]
public abstract class ExampleDataAccessModel : DataAccessModel
{
    [DataAccessObjects]
    public abstract DataAccessObjects<Person> People { get; }
}