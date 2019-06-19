## `ADatabase<TCommand>`

A database.
```csharp
public abstract class Exomia.Database.ADatabase<TCommand>
    : IDatabase, IDisposable

```

Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `void` | Close() |  | 
| `void` | Connect() |  | 
| `void` | Connect(`String` connectionString) |  | 
| `void` | Dispose() | call to dispose the instance. | 


## `DatabaseManager`

Manager for databases. This class cannot be inherited.
```csharp
public class Exomia.Database.DatabaseManager
    : IDatabaseManager

```

Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `void` | Lock(`DatabaseAction<TDatabase>` action) |  | 
| `TResult` | Lock(`DatabaseFunction<TDatabase, TResult>` func) |  | 
| `void` | Register(`Int32` count, `Func<IDatabasePoolContainer<TDatabase>>` createIOPoolContainer = null, `DatabaseAction<TDatabase>` action = null) |  | 
| `void` | Unregister(`DatabaseAction<TDatabase>` action = null) |  | 


## `DatabaseManager<TDatabase>`

Manager for databases.
```csharp
public static class Exomia.Database.DatabaseManager<TDatabase>

```

Static Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `void` | Lock(`DatabaseAction<TDatabase>` action) | `Exomia.Database.IDatabaseManager.Lock``1(Exomia.Database.DatabaseAction{``0})` | 
| `TResult` | Lock(`DatabaseFunction<TDatabase, TResult>` func) | `Exomia.Database.IDatabaseManager.Lock``1(Exomia.Database.DatabaseAction{``0})` | 
| `void` | Register(`Int32` count, `Func<IDatabasePoolContainer<TDatabase>>` createIOPoolContainer = null, `DatabaseAction<TDatabase>` action = null) | `Exomia.Database.IDatabaseManager.Register``1(System.Int32,System.Func{Exomia.Database.IDatabasePoolContainer{``0}},Exomia.Database.DatabaseAction{``0})` | 
| `void` | Unregister(`DatabaseAction<TDatabase>` action = null) | `Exomia.Database.IDatabaseManager.Unregister``1(Exomia.Database.DatabaseAction{``0})` | 


## `IDatabase`

Interface for database.
```csharp
public interface Exomia.Database.IDatabase
    : IDisposable

```

Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `void` | Close() | close a opened connection. | 
| `void` | Connect() | Opens a connection to a database with the specified connection string. | 
| `void` | Connect(`String` connectionString) | Opens a connection to a database with the specified connection string. | 


## `IDatabaseManager`

Interface for database manager.
```csharp
public interface Exomia.Database.IDatabaseManager

```

Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `void` | Lock(`DatabaseAction<TDatabase>` action) |  | 
| `TResult` | Lock(`DatabaseFunction<TDatabase, TResult>` func) |  | 
| `void` | Register(`Int32` count, `Func<IDatabasePoolContainer<TDatabase>>` createIOPoolContainer = null, `DatabaseAction<TDatabase>` action = null) |  | 
| `void` | Unregister(`DatabaseAction<TDatabase>` action = null) |  | 


## `IDatabasePoolContainer`

IDatabasePoolContainer wrapper interface.
```csharp
public interface Exomia.Database.IDatabasePoolContainer
    : IDisposable

```

## `IDatabasePoolContainer<TDatabase>`

IDatabasePoolContainer interface.
```csharp
public interface Exomia.Database.IDatabasePoolContainer<TDatabase>
    : IDatabasePoolContainer, IDisposable

```

Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `void` | Add(`TDatabase` database) | adds a new database. | 
| `IEnumerable<TDatabase>` | Foreach() | iterate over all added databases. | 
| `void` | Lock(`DatabaseAction<TDatabase>` action) | Lock a database from the IO pool and perform an action on it. | 
| `TResult` | Lock(`DatabaseFunction<TDatabase, TResult>` func) | Lock a database from the IO pool and perform an action on it. | 


