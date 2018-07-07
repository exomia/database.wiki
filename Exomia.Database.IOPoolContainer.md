## `MonitorWaitDatabaseIOPoolContainer<TDatabase>`

```csharp
public class Exomia.Database.IOPoolContainer.MonitorWaitDatabaseIOPoolContainer<TDatabase>
    : IDatabasePoolContainer<TDatabase>, IDatabasePoolContainer, IDisposable

```

Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `void` | Add(`TDatabase` database) |  | 
| `void` | Dispose() |  | 
| `IEnumerable<TDatabase>` | Foreach() |  | 
| `void` | Lock(`DatabaseAction<TDatabase>` action) |  | 
| `TResult` | Lock(`DatabaseFunction<TDatabase, TResult>` func) |  | 


## `SemaphoreLockDatabaseIOPoolContainer<TDatabase>`

```csharp
public class Exomia.Database.IOPoolContainer.SemaphoreLockDatabaseIOPoolContainer<TDatabase>
    : IDatabasePoolContainer<TDatabase>, IDatabasePoolContainer, IDisposable

```

Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `void` | Add(`TDatabase` database) |  | 
| `void` | Dispose() |  | 
| `IEnumerable<TDatabase>` | Foreach() |  | 
| `void` | Lock(`DatabaseAction<TDatabase>` action) |  | 
| `TResult` | Lock(`DatabaseFunction<TDatabase, TResult>` func) |  | 


## `SpinWaitDatabaseIOPoolContainer<TDatabase>`

```csharp
public class Exomia.Database.IOPoolContainer.SpinWaitDatabaseIOPoolContainer<TDatabase>
    : IDatabasePoolContainer<TDatabase>, IDatabasePoolContainer, IDisposable

```

Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `void` | Add(`TDatabase` database) |  | 
| `void` | Dispose() |  | 
| `IEnumerable<TDatabase>` | Foreach() |  | 
| `void` | Lock(`DatabaseAction<TDatabase>` action) |  | 
| `TResult` | Lock(`DatabaseFunction<TDatabase, TResult>` func) |  | 


