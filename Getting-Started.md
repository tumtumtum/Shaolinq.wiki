# Defining your Data Access Model

A DataAccessModel defines the set of DataAccessObjects (tables) that in your database. You can define your DataAccessModel by inheriting from the DataAccessModel class.

    public abstract class ExampleDataAccessModel : DataAccessModel
    {
        public abstract DataAccessObjects<Person> People { get; }
    }