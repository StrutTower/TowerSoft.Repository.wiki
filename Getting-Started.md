Start by installing the Nuget package for the database you will be connecting to.

- MySQL - `Install-Package TowerSoft.Repository.MySql`
- SQL Server - `Install-Package TowerSoft.Repository.MicrosoftSql`
- SQLite - `Install-Package TowerSoft.Repository.SQLite`
- InterSystems Caché - _Not on the public Nuget feed_
- InterSystems IRIS - _Not on the public Nuget feed_

Next, create the UnitOfWork class. This handles the connection to the database. I normally create this in the Repository folder of my class library project.

```csharp
public class UnitOfWork : IRepositoryUnitOfWork {
    public UnitOfWork(IConfiguration config) {
        DbAdapter = new MySqlDbAdapter(config.GetConnectionString("default"));
                     // ^ Change the DbAdapter based on the type of database you are connecting to
    }

    public IDbAdapter DbAdapter { get; }

    public void BeginTransaction() {
        DbAdapter.BeginTransaction();
    }

    public void CommitTransaction() {
        DbAdapter.CommitTransaction();
    }

    public void RollbackTransaction() {
        DbAdapter.RollbackTransaction();
    }

    public void Dispose() {
        DbAdapter.Dispose();
    }
    
    // Stores the repositories that have already been initialized
    private readonly Dictionary<Type, object> repos = new Dictionary<Type, object>();

    public TRepo GetRepo<TRepo>() where TRepo : IDbRepository {
        Type type = typeof(TRepo);

        if (!repos.ContainsKey(type)) repos[type] = Activator.CreateInstance(type, this);
        return (TRepo)repos[type];
    }
}
```

[[Creating Repository Classes]]