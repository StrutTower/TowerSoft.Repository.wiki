DbRepositoryKey is a new class that extends DbRepository. It is used for repositories that map to a table with a single primary key and provides extra built-in methods around the primary key.


Initialization is very similar to DbRepository except you have to provide the type for the primary key. The example shows this as `int`

```csharp
public class PersonRepository : DbRepositoryKey<Person, int> {
    
    public PersonRepository(UnitOfWork uow) : base(uow.DbRepository) { }
} 
```

The primary key will be detected from the database mappings. If you have multiple primary keys it will throw an exception.

The following methods are provided by DbRepositoryKey:

- __GetByID()__ and __GetByIDAsync()__
  - Creates a query to pull an entity by the primary key. It will work with your primary key even if it's not called ID. I just used ID because it's more concise.
- __GetByIDs()__ and __GetByIDsAsync()__
  - Similar to GetByID but you can supplied an array of IDs and it will build a IN statement query to pull the entities
- __GetAllDictionary()__ and __GetAllDictionaryAsync()__
  - Return all entities in a dictionary with the primary key as the key of the dictionary.