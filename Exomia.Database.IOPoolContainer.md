# <code>MonitorWaitDatabaseIOPoolContainer<TDatabase></code>

Container for monitor wait database i/o pools. This class cannot be inherited.
```csharp
public class Exomia.Database.IOPoolContainer.MonitorWaitDatabaseIOPoolContainer<TDatabase>
    : IDatabasePoolContainer<TDatabase>, IDatabasePoolContainer, IDisposable

```

## Constructors

&nbsp;&nbsp;&nbsp;&nbsp;<code>.ctor</code> .ctor()<br />
<details><summary><code>.ctor</code> .ctor(<code>Int32</code> capacity)</summary><h3>Summary:</h3><p>Initializes a new instance of the [Exomia.Database.IOPoolContainer.MonitorWaitDatabaseIOPoolContainer`1](Exomia.Database.IOPoolContainer#monitorwaitdatabaseiopoolcontainer`1) class.</p><h3>Parameter:</h3><p><ul><li><code>capacity</code> - The capacity.</li></ul></p><hr /></details>

___
## Methods

&nbsp;&nbsp;&nbsp;&nbsp;<code>void</code> Add(<code>TDatabase</code> database)<br />
&nbsp;&nbsp;&nbsp;&nbsp;<code>void</code> Dispose()<br />
&nbsp;&nbsp;&nbsp;&nbsp;<code>IEnumerable<TDatabase></code> Foreach()<br />
&nbsp;&nbsp;&nbsp;&nbsp;<code>void</code> Lock(<code>DatabaseAction<TDatabase></code> action)<br />
&nbsp;&nbsp;&nbsp;&nbsp;<code>TResult</code> Lock(<code>DatabaseFunction<TDatabase, TResult></code> func)<br />

___
# <code>SemaphoreLockDatabaseIOPoolContainer<TDatabase></code>

Container for semaphore lock database i/o pools. This class cannot be inherited.
```csharp
public class Exomia.Database.IOPoolContainer.SemaphoreLockDatabaseIOPoolContainer<TDatabase>
    : IDatabasePoolContainer<TDatabase>, IDatabasePoolContainer, IDisposable

```

## Constructors

&nbsp;&nbsp;&nbsp;&nbsp;<code>.ctor</code> .ctor()<br />
<details><summary><code>.ctor</code> .ctor(<code>Int32</code> capacity)</summary><h3>Summary:</h3><p>Initializes a new instance of the [Exomia.Database.IOPoolContainer.SemaphoreLockDatabaseIOPoolContainer`1](Exomia.Database.IOPoolContainer#semaphorelockdatabaseiopoolcontainer`1) class.</p><h3>Parameter:</h3><p><ul><li><code>capacity</code> - The capacity.</li></ul></p><hr /></details>

___
## Methods

&nbsp;&nbsp;&nbsp;&nbsp;<code>void</code> Add(<code>TDatabase</code> database)<br />
&nbsp;&nbsp;&nbsp;&nbsp;<code>void</code> Dispose()<br />
&nbsp;&nbsp;&nbsp;&nbsp;<code>IEnumerable<TDatabase></code> Foreach()<br />
&nbsp;&nbsp;&nbsp;&nbsp;<code>void</code> Lock(<code>DatabaseAction<TDatabase></code> action)<br />
&nbsp;&nbsp;&nbsp;&nbsp;<code>TResult</code> Lock(<code>DatabaseFunction<TDatabase, TResult></code> func)<br />

___
# <code>SpinWaitDatabaseIOPoolContainer<TDatabase></code>

Container for spin wait database i/o pools. This class cannot be inherited.
```csharp
public class Exomia.Database.IOPoolContainer.SpinWaitDatabaseIOPoolContainer<TDatabase>
    : IDatabasePoolContainer<TDatabase>, IDatabasePoolContainer, IDisposable

```

## Constructors

&nbsp;&nbsp;&nbsp;&nbsp;<code>.ctor</code> .ctor()<br />
<details><summary><code>.ctor</code> .ctor(<code>Int32</code> capacity)</summary><h3>Summary:</h3><p>Initializes a new instance of the [Exomia.Database.IOPoolContainer.SpinWaitDatabaseIOPoolContainer`1](Exomia.Database.IOPoolContainer#spinwaitdatabaseiopoolcontainer`1) class.</p><h3>Parameter:</h3><p><ul><li><code>capacity</code> - The capacity.</li></ul></p><hr /></details>

___
## Methods

&nbsp;&nbsp;&nbsp;&nbsp;<code>void</code> Add(<code>TDatabase</code> database)<br />
&nbsp;&nbsp;&nbsp;&nbsp;<code>void</code> Dispose()<br />
&nbsp;&nbsp;&nbsp;&nbsp;<code>IEnumerable<TDatabase></code> Foreach()<br />
&nbsp;&nbsp;&nbsp;&nbsp;<code>void</code> Lock(<code>DatabaseAction<TDatabase></code> action)<br />
&nbsp;&nbsp;&nbsp;&nbsp;<code>TResult</code> Lock(<code>DatabaseFunction<TDatabase, TResult></code> func)<br />

___
