# <code>MonitorWaitDatabaseIOPoolContainer<TDatabase></code>

Container for monitor wait database i/o pools. This class cannot be inherited.
```csharp
public class Exomia.Database.IOPoolContainer.MonitorWaitDatabaseIOPoolContainer<TDatabase>
    : IDatabasePoolContainer<TDatabase>, IDatabasePoolContainer, IDisposable

```

## Constructors

<dl>&nbsp;&nbsp;&nbsp;&nbsp;<code>.ctor</code> MonitorWaitDatabaseIOPoolContainer`1()<br /></dl>
<details><summary><code>.ctor</code> MonitorWaitDatabaseIOPoolContainer`1(<code>Int32</code> capacity)</summary><h3>Summary:</h3><p>Initializes a new instance of the <a href="Exomia.Database.IOPoolContainer#monitorwaitdatabaseiopoolcontainer`1">Exomia.Database.IOPoolContainer.MonitorWaitDatabaseIOPoolContainer`1</a> class.</p><h3>Parameter:</h3><p><ul><li><code>capacity</code> - The capacity.</li></ul></p><hr /></details>

___
## Methods

<dl>&nbsp;&nbsp;&nbsp;&nbsp;<code>void</code> Add(<code>TDatabase</code> database)<br /></dl>
<dl>&nbsp;&nbsp;&nbsp;&nbsp;<code>void</code> Dispose()<br /></dl>
<dl>&nbsp;&nbsp;&nbsp;&nbsp;<code>IEnumerable<TDatabase></code> Foreach()<br /></dl>
<dl>&nbsp;&nbsp;&nbsp;&nbsp;<code>void</code> Lock(<code>DatabaseAction<TDatabase></code> action)<br /></dl>
<dl>&nbsp;&nbsp;&nbsp;&nbsp;<code>TResult</code> Lock(<code>DatabaseFunction<TDatabase, TResult></code> func)<br /></dl>

___
# <code>SemaphoreLockDatabaseIOPoolContainer<TDatabase></code>

Container for semaphore lock database i/o pools. This class cannot be inherited.
```csharp
public class Exomia.Database.IOPoolContainer.SemaphoreLockDatabaseIOPoolContainer<TDatabase>
    : IDatabasePoolContainer<TDatabase>, IDatabasePoolContainer, IDisposable

```

## Constructors

<dl>&nbsp;&nbsp;&nbsp;&nbsp;<code>.ctor</code> SemaphoreLockDatabaseIOPoolContainer`1()<br /></dl>
<details><summary><code>.ctor</code> SemaphoreLockDatabaseIOPoolContainer`1(<code>Int32</code> capacity)</summary><h3>Summary:</h3><p>Initializes a new instance of the <a href="Exomia.Database.IOPoolContainer#semaphorelockdatabaseiopoolcontainer`1">Exomia.Database.IOPoolContainer.SemaphoreLockDatabaseIOPoolContainer`1</a> class.</p><h3>Parameter:</h3><p><ul><li><code>capacity</code> - The capacity.</li></ul></p><hr /></details>

___
## Methods

<dl>&nbsp;&nbsp;&nbsp;&nbsp;<code>void</code> Add(<code>TDatabase</code> database)<br /></dl>
<dl>&nbsp;&nbsp;&nbsp;&nbsp;<code>void</code> Dispose()<br /></dl>
<dl>&nbsp;&nbsp;&nbsp;&nbsp;<code>IEnumerable<TDatabase></code> Foreach()<br /></dl>
<dl>&nbsp;&nbsp;&nbsp;&nbsp;<code>void</code> Lock(<code>DatabaseAction<TDatabase></code> action)<br /></dl>
<dl>&nbsp;&nbsp;&nbsp;&nbsp;<code>TResult</code> Lock(<code>DatabaseFunction<TDatabase, TResult></code> func)<br /></dl>

___
# <code>SpinWaitDatabaseIOPoolContainer<TDatabase></code>

Container for spin wait database i/o pools. This class cannot be inherited.
```csharp
public class Exomia.Database.IOPoolContainer.SpinWaitDatabaseIOPoolContainer<TDatabase>
    : IDatabasePoolContainer<TDatabase>, IDatabasePoolContainer, IDisposable

```

## Constructors

<dl>&nbsp;&nbsp;&nbsp;&nbsp;<code>.ctor</code> SpinWaitDatabaseIOPoolContainer`1()<br /></dl>
<details><summary><code>.ctor</code> SpinWaitDatabaseIOPoolContainer`1(<code>Int32</code> capacity)</summary><h3>Summary:</h3><p>Initializes a new instance of the <a href="Exomia.Database.IOPoolContainer#spinwaitdatabaseiopoolcontainer`1">Exomia.Database.IOPoolContainer.SpinWaitDatabaseIOPoolContainer`1</a> class.</p><h3>Parameter:</h3><p><ul><li><code>capacity</code> - The capacity.</li></ul></p><hr /></details>

___
## Methods

<dl>&nbsp;&nbsp;&nbsp;&nbsp;<code>void</code> Add(<code>TDatabase</code> database)<br /></dl>
<dl>&nbsp;&nbsp;&nbsp;&nbsp;<code>void</code> Dispose()<br /></dl>
<dl>&nbsp;&nbsp;&nbsp;&nbsp;<code>IEnumerable<TDatabase></code> Foreach()<br /></dl>
<dl>&nbsp;&nbsp;&nbsp;&nbsp;<code>void</code> Lock(<code>DatabaseAction<TDatabase></code> action)<br /></dl>
<dl>&nbsp;&nbsp;&nbsp;&nbsp;<code>TResult</code> Lock(<code>DatabaseFunction<TDatabase, TResult></code> func)<br /></dl>

___
