## Breaking Changes

1. Version 4 has a couple of breaking changes. All references to System.ComponentModel have to removed. The following attributes have been added to replace the ones that were used:

| Old Attribute | New Attribute | Description |
|---------------|---------------|-------------|
| [Table]       | [TableName]   | Set the name of the table in the database if it's different than the class name |
| [Key]         | [KeyMap]      | Set the property as a primary key that does not auto increment |
| [Column]      | [ColumnMap]   | Set the name of the column that the property is mapped to |
| [NotMapped]   | [SkipMapping] | Set the property to not be mapped to any database columns |


2. Removed the option to automatically ignore properties that end with '_Object' or '_Objects'. Switch to using the [SkipMapping] attribute instead


## New Features

Added DbRepositoryKey. More details here: [[Using DbRepositoryKey]]
