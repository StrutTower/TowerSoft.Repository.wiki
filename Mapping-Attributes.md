When using the Property Name method for initializing a repository, attributes can be used on the class and properties to configure the database mapping.

## [TableName("databaseTableName")]
The TableNameAttribute can be used to manually set the name of the database table if the name doesn't match the class name

Placement: Class

Example:
```csharp
[TableName("databaseTableName")]
public class Person {
```

## [Autonumber]
The AutonumberAttribute is used to map a property as a primary key with autonumber/autoincrement

Placement: Property

Example:
```csharp
[Autonumber]
public int ID { get; set; }
```

## [KeyMap]
The KeyMapAttribute is use to map a property as a primary key. Similar to [Key] in EntityFramework.

Placement: Property

Example:
```csharp
[KeyMap]
public int ID { get; set; }
```

## [ColumnMap]
The ColumnMapAttribute is use to set a column name that is different from the property name. Similar to [Column] in EntityFramework.

Placement: Property

Example:
```csharp
[ColumnMap("Active")]
public bool IsActive { get; set; }
```

## [SkipMapping]
The SkipMappingAttribute is used to prevent mapping a property to a database column. Use this if you have an extra property that doesn't match any database column. Similar to [NotMapped] in EntityFramework.

Placement: Property

Example:
```csharp
[SkipMapping]
public string PropertyWithoutDatabaseColumn { get; set; }
```