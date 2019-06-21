# <code>ADatabase<TCommand></code>

A database.
```csharp
public abstract class Exomia.Database.ADatabase<TCommand>
    : IDatabase, IDisposable

```

## Constructors

<details><summary><code>.ctor</code> ADatabase`1()</summary><h3>Summary:</h3><p>ADatabase constructor.</p><hr /></details>

___
## Fields

<details><summary><code>DbConnection</code> _connection</summary><h3>Summary:</h3><p>connection.</p><hr /></details>
<details><summary><code>String</code> _connectionString</summary><h3>Summary:</h3><p>connectionString.</p><hr /></details>
<details><summary><code>Boolean</code> _disposed</summary><h3>Summary:</h3><p>true if the instance is allready disposed; false otherwise.</p><hr /></details>

___
## Methods

<details><summary><code>void</code> Add(<code>Int32</code> index, <code>String</code> query, <code>PrepareDbCommand<TCommand></code> action = null, <code>Boolean</code> prepare = True)</summary><h3>Summary:</h3><p>Add a new Command to the command list the command will be prepared after action.</p><h3>Parameter:</h3><p><ul><li><code>index</code> - index.</li><li><code>query</code> - query.</li><li><code>action</code> - (Optional) action.</li><li><code>prepare</code> - (Optional) true if prepare command; false oherwise.</li></ul></p><hr /></details>
<details><summary><code>void</code> Add(<code>TPrim</code> index, <code>String</code> query, <code>PrepareDbCommand<TCommand></code> action = null, <code>Boolean</code> prepare = True)</summary><h3>Summary:</h3><p>Add a new Command to the command list the command will be prepared after action.</p><h3>Parameter:</h3><p><ul><li><code>index</code> - index.</li><li><code>query</code> - query.</li><li><code>action</code> - (Optional) action.</li><li><code>prepare</code> - (Optional) true if prepare command; false oherwise.</li></ul></p><hr /></details>
<details><summary><code>void</code> Close()</summary><h3>Summary:</h3><p>close a opened connection.</p><hr /></details>
<details><summary><code>void</code> Connect()</summary><h3>Summary:</h3><p>Opens a connection to a database with the specified connection string.</p><hr /></details>
<details><summary><code>void</code> Connect(<code>String</code> connectionString)</summary><h3>Summary:</h3><p>sets the connection string and call Connect() <a href="Exomia.Database.IDatabase#connect">Exomia.Database.IDatabase.Connect</a> for details.</p><h3>Parameter:</h3><p><ul><li><code>connectionString</code> - The connection string to connect.</li></ul></p><hr /></details>
<details><summary><code>Boolean</code> CreateConnection(<code>DbConnection&</code> connection)</summary><h3>Summary:</h3><p>create a new database connection.</p><h3>Parameter:</h3><p><ul><li><code>connection</code> - [out] out DbConnection.</li></ul></p><hr /></details>
<details><summary><code>void</code> Dispose()</summary><h3>Summary:</h3><p>call to dispose the instance.</p><hr /></details>
<details><summary><code>TCommand</code> Get(<code>Int32</code> index, <code>Object[]</code> args)</summary><h3>Summary:</h3><p>get a database command from the command list.</p><h3>Parameter:</h3><p><ul><li><code>index</code> - index.</li><li><code>args</code> - arguments.</li></ul></p><hr /></details>
<details><summary><code>TCommand</code> Get(<code>TPrim</code> index, <code>Object[]</code> args)</summary><h3>Summary:</h3><p>get a database command from the command list.</p><h3>Parameter:</h3><p><ul><li><code>index</code> - index.</li><li><code>args</code> - arguments.</li></ul></p><hr /></details>
<details><summary><code>void</code> OnClosed()</summary><h3>Summary:</h3><p>called than a connection is closed.</p><hr /></details>
<details><summary><code>void</code> OnConnected()</summary><h3>Summary:</h3><p>called than a new connection is established.</p><hr /></details>
<details><summary><code>void</code> OnDispose(<code>Boolean</code> disposing)</summary><h3>Summary:</h3><p>called then the instance is disposing.</p><h3>Parameter:</h3><p><ul><li><code>disposing</code> - true if user code; false called by finalizer.</li></ul></p><hr /></details>
<details><summary><code>void</code> PrepareCommands()</summary><h3>Summary:</h3><p>called after a valid connection is established.</p><hr /></details>

___
## Static Fields

<details><summary><code>Int32</code> DATABASE_TIMEOUT</summary><h3>Summary:</h3><p>DATABASE_TIMEOUT.</p><hr /></details>

___
# <code>DatabaseManager</code>

Manager for databases. This class cannot be inherited.
```csharp
public class Exomia.Database.DatabaseManager
    : IDatabaseManager

```

## Constructors

<details><summary><code>.ctor</code> DatabaseManager()</summary><h3>Summary:</h3><p>DatabaseManager constructor.</p><hr /></details>

___
## Methods

<details><summary><code>void</code> Lock(<code>DatabaseAction<TDatabase></code> action)</summary><h3>Summary:</h3><p>Lock a database from the IO pool and perform an action on it.</p><h3>Parameter:</h3><p><ul><li><code>action</code> - Called then a new database is initialized.</li></ul></p><hr /></details>
<details><summary><code>TResult</code> Lock(<code>DatabaseFunction<TDatabase, TResult></code> func)</summary><h3>Summary:</h3><p>Lock a database from the IO pool and perform a function on it.</p><h3>Parameter:</h3><p><ul><li><code>func</code> - The function.</li></ul></p><hr /></details>
<details><summary><code>void</code> Register(<code>Int32</code> count, <code>Func<IDatabasePoolContainer<TDatabase>></code> createIOPoolContainer = null, <code>DatabaseAction<TDatabase></code> action = null)</summary><h3>Summary:</h3><p>Register a new database IO pool.</p><h3>Parameter:</h3><p><ul><li><code>count</code> - count to register.</li><li><code>createIOPoolContainer</code> - (Optional) function to create a new                 IDatabasePoolContainer{TDatabase}</li><li><code>action</code> - (Optional) called then a new database is initialized.</li></ul></p><hr /></details>
<details><summary><code>void</code> Unregister(<code>DatabaseAction<TDatabase></code> action = null)</summary><h3>Summary:</h3><p>Unregister a database IO pool.</p><h3>Parameter:</h3><p><ul><li><code>action</code> - (Optional) called for every initialized database.</li></ul></p><hr /></details>

___
# <code>DatabaseManager<TDatabase></code>

Manager for databases.
```csharp
public static class Exomia.Database.DatabaseManager<TDatabase>

```

## Static Methods

<details><summary><code>void</code> Lock(<code>DatabaseAction<TDatabase></code> action)</summary><h3>Summary:</h3><p><a href="Exomia.Database.IDatabaseManager.Lock``1(Exomia.Database#databaseaction{``0})">Exomia.Database.IDatabaseManager.Lock``1(Exomia.Database.DatabaseAction{``0})</a></p><h3>Parameter:</h3><p><ul><li><code>action</code> - The action.</li></ul></p><hr /></details>
<details><summary><code>TResult</code> Lock(<code>DatabaseFunction<TDatabase, TResult></code> func)</summary><h3>Summary:</h3><p><a href="Exomia.Database.IDatabaseManager.Lock``2(Exomia.Database#databasefunction{``0,``1})">Exomia.Database.IDatabaseManager.Lock``2(Exomia.Database.DatabaseFunction{``0,``1})</a></p><h3>Parameter:</h3><p><ul><li><code>func</code> - The function.</li></ul></p><hr /></details>
<details><summary><code>void</code> Register(<code>Int32</code> count, <code>Func<IDatabasePoolContainer<TDatabase>></code> createIOPoolContainer = null, <code>DatabaseAction<TDatabase></code> action = null)</summary><h3>Summary:</h3><p><a href="Exomia.Database.IDatabaseManager.Register``1(System.Int32,System.Func{Exomia.Database.IDatabasePoolContainer{``0}},Exomia.Database#databaseaction{``0})">Exomia.Database.IDatabaseManager.Register``1(System.Int32,System.Func{Exomia.Database.IDatabasePoolContainer{``0}},Exomia.Database.DatabaseAction{``0})</a></p><h3>Parameter:</h3><p><ul><li><code>count</code> - Number of.</li><li><code>createIOPoolContainer</code> - (Optional) The create i/o pool container.</li><li><code>action</code> - (Optional) The action.</li></ul></p><hr /></details>
<details><summary><code>void</code> Unregister(<code>DatabaseAction<TDatabase></code> action = null)</summary><h3>Summary:</h3><p><a href="Exomia.Database.IDatabaseManager.Unregister``1(Exomia.Database#databaseaction{``0})">Exomia.Database.IDatabaseManager.Unregister``1(Exomia.Database.DatabaseAction{``0})</a></p><h3>Parameter:</h3><p><ul><li><code>action</code> - (Optional) The action.</li></ul></p><hr /></details>

___
# <code>IDatabase</code>

Interface for database.
```csharp
public interface Exomia.Database.IDatabase
    : IDisposable

```

## Methods

<details><summary><code>void</code> Close()</summary><h3>Summary:</h3><p>close a opened connection.</p><hr /></details>
<details><summary><code>void</code> Connect()</summary><h3>Summary:</h3><p>Opens a connection to a database with the specified connection string.</p><hr /></details>
<details><summary><code>void</code> Connect(<code>String</code> connectionString)</summary><h3>Summary:</h3><p>sets the connection string and call Connect() <a href="Exomia.Database.IDatabase#connect">Exomia.Database.IDatabase.Connect</a> for details.</p><h3>Parameter:</h3><p><ul><li><code>connectionString</code> - The connection string to connect.</li></ul></p><hr /></details>

___
# <code>IDatabaseManager</code>

Interface for database manager.
```csharp
public interface Exomia.Database.IDatabaseManager

```

## Methods

<details><summary><code>void</code> Lock(<code>DatabaseAction<TDatabase></code> action)</summary><h3>Summary:</h3><p>Lock a database from the IO pool and perform an action on it.</p><h3>Parameter:</h3><p><ul><li><code>action</code> - Called then a new database is initialized.</li></ul></p><hr /></details>
<details><summary><code>TResult</code> Lock(<code>DatabaseFunction<TDatabase, TResult></code> func)</summary><h3>Summary:</h3><p>Lock a database from the IO pool and perform a function on it.</p><h3>Parameter:</h3><p><ul><li><code>func</code> - The function.</li></ul></p><hr /></details>
<details><summary><code>void</code> Register(<code>Int32</code> count, <code>Func<IDatabasePoolContainer<TDatabase>></code> createIOPoolContainer = null, <code>DatabaseAction<TDatabase></code> action = null)</summary><h3>Summary:</h3><p>Register a new database IO pool.</p><h3>Parameter:</h3><p><ul><li><code>count</code> - count to register.</li><li><code>createIOPoolContainer</code> - (Optional) function to create a new                 IDatabasePoolContainer{TDatabase}</li><li><code>action</code> - (Optional) called then a new database is initialized.</li></ul></p><hr /></details>
<details><summary><code>void</code> Unregister(<code>DatabaseAction<TDatabase></code> action = null)</summary><h3>Summary:</h3><p>Unregister a database IO pool.</p><h3>Parameter:</h3><p><ul><li><code>action</code> - (Optional) called for every initialized database.</li></ul></p><hr /></details>

___
# <code>IDatabasePoolContainer</code>

IDatabasePoolContainer wrapper interface.
```csharp
public interface Exomia.Database.IDatabasePoolContainer
    : IDisposable

```

# <code>IDatabasePoolContainer<TDatabase></code>

IDatabasePoolContainer interface.
```csharp
public interface Exomia.Database.IDatabasePoolContainer<TDatabase>
    : IDatabasePoolContainer, IDisposable

```

## Methods

<details><summary><code>void</code> Add(<code>TDatabase</code> database)</summary><h3>Summary:</h3><p>adds a new database.</p><h3>Parameter:</h3><p><ul><li><code>database</code> - database to add.</li></ul></p><hr /></details>
<details><summary><code>IEnumerable<TDatabase></code> Foreach()</summary><h3>Summary:</h3><p>iterate over all added databases.</p><hr /></details>
<details><summary><code>void</code> Lock(<code>DatabaseAction<TDatabase></code> action)</summary><h3>Summary:</h3><p>Lock a database from the IO pool and perform an action on it.</p><h3>Parameter:</h3><p><ul><li><code>action</code> - the action to perform.</li></ul></p><hr /></details>
<details><summary><code>TResult</code> Lock(<code>DatabaseFunction<TDatabase, TResult></code> func)</summary><h3>Summary:</h3><p>Lock a database from the IO pool and perform a function on it.</p><h3>Parameter:</h3><p><ul><li><code>func</code> - the function to call.</li></ul></p><hr /></details>

___
