## `MonitorWaitDatabaseIOPoolContainer<TDatabase>`

Container for monitor wait database i/o pools. This class cannot be inherited.
```csharp
public class Exomia.Database.IOPoolContainer.MonitorWaitDatabaseIOPoolContainer<TDatabase>
    : IDatabasePoolContainer<TDatabase>, IDatabasePoolContainer, IDisposable

```

Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `void` | Add(`TDatabase` database) | <inheritdoc /> | 
| `void` | Dispose() | <inheritdoc /> | 
| `IEnumerable<TDatabase>` | Foreach() | <inheritdoc /> | 
| `void` | Lock(`DatabaseAction<TDatabase>` action) | <inheritdoc /> | 
| `TResult` | Lock(`DatabaseFunction<TDatabase, TResult>` func) | <inheritdoc /> | 


## `SemaphoreLockDatabaseIOPoolContainer<TDatabase>`

Container for semaphore lock database i/o pools. This class cannot be inherited.
```csharp
public class Exomia.Database.IOPoolContainer.SemaphoreLockDatabaseIOPoolContainer<TDatabase>
    : IDatabasePoolContainer<TDatabase>, IDatabasePoolContainer, IDisposable

```

Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `void` | Add(`TDatabase` database) | <inheritdoc /> | 
| `void` | Dispose() | <inheritdoc /> | 
| `IEnumerable<TDatabase>` | Foreach() | <inheritdoc /> | 
| `void` | Lock(`DatabaseAction<TDatabase>` action) | <inheritdoc /> | 
| `TResult` | Lock(`DatabaseFunction<TDatabase, TResult>` func) | <inheritdoc /> | 


## `SpinWaitDatabaseIOPoolContainer<TDatabase>`

Container for spin wait database i/o pools. This class cannot be inherited.
```csharp
public class Exomia.Database.IOPoolContainer.SpinWaitDatabaseIOPoolContainer<TDatabase>
    : IDatabasePoolContainer<TDatabase>, IDatabasePoolContainer, IDisposable

```

Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `void` | Add(`TDatabase` database) | <inheritdoc /> | 
| `void` | Dispose() | <inheritdoc /> | 
| `IEnumerable<TDatabase>` | Foreach() | <inheritdoc /> | 
| `void` | Lock(`DatabaseAction<TDatabase>` action) | <inheritdoc /> | 
| `TResult` | Lock(`DatabaseFunction<TDatabase, TResult>` func) | <inheritdoc /> | 


