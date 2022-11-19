Start by installing the Nuget package(s) for the database types you will be connecting to.

- MySQL - `Install-Package TowerSoft.Repository.MySql`
- SQL Server - `Install-Package TowerSoft.Repository.MicrosoftSql`
- SQLite - `Install-Package TowerSoft.Repository.SQLite`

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

    private readonly Dictionary<Type, object> repos = new Dictionary<Type, object>();

    public TRepo GetRepo<TRepo>() where TRepo : IDbRepository {
        Type type = typeof(TRepo);

        if (!repos.ContainsKey(type)) repos[type] = Activator.CreateInstance(type, this);
        return (TRepo)repos[type];
    }
}
```