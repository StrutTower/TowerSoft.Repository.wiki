There are 3 ways to initialize a repository class. 

- Manually writing out the database mapping in the repository [Some text](#manual-mapping)
- Using the property names and data attributes of the domain object [Some text](#property-names)
- Using an [[EntityMap]] class to define the mapping [Some text](#entity-maps)

For the example I'll use a basic person object:

```csharp
public class Person {
    public int ID { get; set; }
    public string DisplayName { get; set; }
    public DateTime CreatedOn { get; set; }
    public DateTime DateOfBirth { get; set; }
    public bool IsActive { get; set; }
}
```

## Manual Mapping

```csharp
public class PersonRepository : DbRepository<Person> {
    public PersonRepository(UnitOfWork uow) : base(uow.DbAdapter, GetMaps()) { }

    private static ICollection<IMap>() {
        new AutonumberMap("ID"),
        new Map("DisplayName"),
        new Map("CreatedOn"),
        new Map("DateOfBirth"),
        new Map("IsActive")

        // If the C# property doesn't match the database column name then the second parameter can be used
        // new Map("PropertyName", "DatabaseColumnName")
    }
}
```

## Property Names

```csharp
public class PersonRepository : DbRepository<Person> {
    public PersonRepository(UnitOfWork uow) : base(uow.DbAdapter) { }
}
```


```csharp
//[Table("DatabaseTableName")]
public class Person {
    [Autonumber]
    public int ID { get; set; }

    //[ColumnMap("DatabaseColumnName")]
    public string DisplayName { get; set; }

    public DateTime CreatedOn { get; set; }

    public DateTime DateOfBirth { get; set; }

    public bool IsActive { get; set; }
}
```

## Entity Maps