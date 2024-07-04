
Creating a query for a single column

```csharp
public class PersonRepository : DbRepository<Person> {

    // Returns a single entity with a matching ID
    public Person GetByID(int id) {
        return GetSingleEntity(WhereEqual(x => x.ID, id));
    }

    // Returns all entities with IsActive equal to true
    public List<Person> GetActive() {
        return GetEntities(WhereEqual(x => x.IsActive, true));
    }

    // Returns all entities with a CreatedOn date before the supplied DateTime
    public List<Person> GetCreatedBefore(DateTime datetime) {
        return GetEntities(Where(x => x.CreatedOn, Comparison.LessThan, datetime));
    }

    // Return all entities that contain the supplied string in the DisplayName field
    public List<Person> SearchDisplayName(string q) {
        return GetEntities(Where(x => x.DisplayName, Comparison.LikeBothSidesWildcard, q));
    }
}
```

Creating a query for multiple columns
```csharp

```