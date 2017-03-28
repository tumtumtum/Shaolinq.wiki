# Intro to Default Values

Types all follow C# CLR conventions. That is -- value types are converted to `NOT NULL` column types and reference types remain SQL nullable. You can declare default values for properties using the `Platform.Validation.DefaultValueAttribute`. Properties with default values are converted to SQL columns with `DEFAULT VALUE` constraints. New objects with NOT NULL (value type or `ValueRequired = true`) properties must be explicitly set before the object is committed to the database. Failing to do so will result in a `MissingPropertyValueException` originating from there database.

If you have a value type `(int, long, GUID, etc)` that you would like to be nullable, use nullable types e.g. `int?, long?, GUID?`.