## `ADatabase<TCommand>`

A database.
```csharp
public abstract class Exomia.Database.ADatabase<TCommand>
    : IDatabase, IDisposable

```

Constructors

| Type | Name | Summary | 
| --- | --- | --- | 
| `.ctor` | ADatabase`1() | ADatabase constructor. | 


Fields

| Type | Name | Summary | 
| --- | --- | --- | 
| `DbConnection` | _connection | connection. | 
| `String` | _connectionString | connectionString. | 
| `Boolean` | _disposed | true if the instance is allready disposed; false otherwise. | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `void` | Add(`Int32` index, `String` query, `PrepareDbCommand<TCommand>` action = null, `Boolean` prepare = True) | Add a new Command to the command list the command will be prepared after action. | 
| `void` | Add(`TPrim` index, `String` query, `PrepareDbCommand<TCommand>` action = null, `Boolean` prepare = True) | Add a new Command to the command list the command will be prepared after action. | 
| `void` | Close() | close a opened connection. | 
| `void` | Connect() | Opens a connection to a database with the specified connection string. | 
| `void` | Connect(`String` connectionString) | Opens a connection to a database with the specified connection string. | 
| `Boolean` | CreateConnection(`DbConnection&` connection) | create a new database connection. | 
| `void` | Dispose() | call to dispose the instance. | 
| `TCommand` | Get(`Int32` index, `Object[]` args) | get a database command from the command list. | 
| `TCommand` | Get(`TPrim` index, `Object[]` args) | get a database command from the command list. | 
| `void` | OnClosed() | called than a connection is closed. | 
| `void` | OnConnected() | called than a new connection is established. | 
| `void` | OnDispose(`Boolean` disposing) | called then the instance is disposing. | 
| `void` | PrepareCommands() | called after a valid connection is established. | 


Static Fields

| Type | Name | Summary | 
| --- | --- | --- | 
| `Int32` | DATABASE_TIMEOUT | DATABASE_TIMEOUT. | 


## `DatabaseManager`

Manager for databases. This class cannot be inherited.
```csharp
public class Exomia.Database.DatabaseManager
    : IDatabaseManager

```

Constructors

| Type | Name | Summary | 
| --- | --- | --- | 
| `.ctor` | DatabaseManager() | DatabaseManager constructor. | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `void` | Lock(`DatabaseAction<TDatabase>` action) | Lock a database from the IO pool and perform an action on it. | 
| `TResult` | Lock(`DatabaseFunction<TDatabase, TResult>` func) | Lock a database from the IO pool and perform an action on it. | 
| `void` | Register(`Int32` count, `Func<IDatabasePoolContainer<TDatabase>>` createIOPoolContainer = null, `DatabaseAction<TDatabase>` action = null) | Register a new database IO pool. | 
| `void` | Unregister(`DatabaseAction<TDatabase>` action = null) | Unregister a database IO pool. | 


## `DatabaseManager<TDatabase>`

Manager for databases.
```csharp
public static class Exomia.Database.DatabaseManager<TDatabase>

```

Static Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `void` | Lock(`DatabaseAction<TDatabase>` action) | [Exomia.Database.IDatabaseManager.Lock``1(Exomia.Database.DatabaseAction{``0})](Exomia.Database.IDatabaseManager.Lock``1(Exomia.Database#databaseaction{``0})) | 
| `TResult` | Lock(`DatabaseFunction<TDatabase, TResult>` func) | [Exomia.Database.IDatabaseManager.Lock``1(Exomia.Database.DatabaseAction{``0})](Exomia.Database.IDatabaseManager.Lock``1(Exomia.Database#databaseaction{``0})) | 
| `void` | Register(`Int32` count, `Func<IDatabasePoolContainer<TDatabase>>` createIOPoolContainer = null, `DatabaseAction<TDatabase>` action = null) | [Exomia.Database.IDatabaseManager.Register``1(System.Int32,System.Func{Exomia.Database.IDatabasePoolContainer{``0}},Exomia.Database.DatabaseAction{``0})](Exomia.Database.IDatabaseManager.Register``1(System.Int32,System.Func{Exomia.Database.IDatabasePoolContainer{``0}},Exomia.Database#databaseaction{``0})) | 
| `void` | Unregister(`DatabaseAction<TDatabase>` action = null) | [Exomia.Database.IDatabaseManager.Unregister``1(Exomia.Database.DatabaseAction{``0})](Exomia.Database.IDatabaseManager.Unregister``1(Exomia.Database#databaseaction{``0})) | 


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
| `void` | Lock(`DatabaseAction<TDatabase>` action) | Lock a database from the IO pool and perform an action on it. | 
| `TResult` | Lock(`DatabaseFunction<TDatabase, TResult>` func) | Lock a database from the IO pool and perform an action on it. | 
| `void` | Register(`Int32` count, `Func<IDatabasePoolContainer<TDatabase>>` createIOPoolContainer = null, `DatabaseAction<TDatabase>` action = null) | Register a new database IO pool. | 
| `void` | Unregister(`DatabaseAction<TDatabase>` action = null) | Unregister a database IO pool. | 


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


