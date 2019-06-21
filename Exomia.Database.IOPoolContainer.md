## `MonitorWaitDatabaseIOPoolContainer<TDatabase>`

Container for monitor wait database i/o pools. This class cannot be inherited.
```csharp
public class Exomia.Database.IOPoolContainer.MonitorWaitDatabaseIOPoolContainer<TDatabase>
    : IDatabasePoolContainer<TDatabase>, IDatabasePoolContainer, IDisposable

```

Constructors

| Type | Name | Summary | 
| --- | --- | --- | 
| `.ctor` | MonitorWaitDatabaseIOPoolContainer`1() |  | 
| `.ctor` | MonitorWaitDatabaseIOPoolContainer`1(`Int32` capacity) |  | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `void` | Add(`TDatabase` database) |  | 
| `void` | Dispose() |  | 
| `IEnumerable<TDatabase>` | Foreach() |  | 
| `void` | Lock(`DatabaseAction<TDatabase>` action) |  | 
| `TResult` | Lock(`DatabaseFunction<TDatabase, TResult>` func) |  | 


## `SemaphoreLockDatabaseIOPoolContainer<TDatabase>`

Container for semaphore lock database i/o pools. This class cannot be inherited.
```csharp
public class Exomia.Database.IOPoolContainer.SemaphoreLockDatabaseIOPoolContainer<TDatabase>
    : IDatabasePoolContainer<TDatabase>, IDatabasePoolContainer, IDisposable

```

Constructors

| Type | Name | Summary | 
| --- | --- | --- | 
| `.ctor` | SemaphoreLockDatabaseIOPoolContainer`1() |  | 
| `.ctor` | SemaphoreLockDatabaseIOPoolContainer`1(`Int32` capacity) |  | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `void` | Add(`TDatabase` database) |  | 
| `void` | Dispose() |  | 
| `IEnumerable<TDatabase>` | Foreach() |  | 
| `void` | Lock(`DatabaseAction<TDatabase>` action) |  | 
| `TResult` | Lock(`DatabaseFunction<TDatabase, TResult>` func) |  | 


## `SpinWaitDatabaseIOPoolContainer<TDatabase>`

Container for spin wait database i/o pools. This class cannot be inherited.
```csharp
public class Exomia.Database.IOPoolContainer.SpinWaitDatabaseIOPoolContainer<TDatabase>
    : IDatabasePoolContainer<TDatabase>, IDatabasePoolContainer, IDisposable

```

Constructors

| Type | Name | Summary | 
| --- | --- | --- | 
| `.ctor` | SpinWaitDatabaseIOPoolContainer`1() |  | 
| `.ctor` | SpinWaitDatabaseIOPoolContainer`1(`Int32` capacity) |  | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `void` | Add(`TDatabase` database) |  | 
| `void` | Dispose() |  | 
| `IEnumerable<TDatabase>` | Foreach() |  | 
| `void` | Lock(`DatabaseAction<TDatabase>` action) |  | 
| `TResult` | Lock(`DatabaseFunction<TDatabase, TResult>` func) |  | 


