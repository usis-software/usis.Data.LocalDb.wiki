# Manager Class
 

Provides methods to manage LocalDB instances.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;usis.Data.LocalDb.Manager<br />
**Namespace:**&nbsp;<a href="5e04dee0-a2c8-5aa1-04ae-95a1020e02de">usis.Data.LocalDb</a><br />**Assembly:**&nbsp;usis.Data.LocalDb (in usis.Data.LocalDb.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
public sealed class Manager : IDisposable
```

The Manager type exposes the following members.


## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="fb6b12cd-9b8b-fbbf-f154-773136050acc">Create</a></td><td>
Creates a new instance of the Manager class.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="8d1e73bf-4cd7-dbfd-6b4e-82baf4531a2d">CreateInstance</a></td><td>
Creates a new SQL Server Express LocalDB instance.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="423d0811-7613-423e-e244-64d5eccaa2fb">DeleteInstance</a></td><td>
Removes the specified SQL Server Express LocalDB instance.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="c2f0d4b8-738e-33ce-8579-96b7168d4b6d">Dispose</a></td><td>
Performs application-defined tasks associated with freeing, releasing, or resetting unmanaged resources.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">GetHashCode</a></td><td>
Serves as the default hash function.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="c3103c04-1f77-6121-7b7f-e7a5854efc83">GetInstanceInfo</a></td><td>
Gets information for the specified SQL Server Express LocalDB instance, such as whether it exists, the LocalDB version it uses, whether it is running, and so on.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Code example](media/CodeExample.png "Code example")</td><td><a href="80b94e5c-8ae3-a33a-d124-566eb39fcfe5">GetInstances</a></td><td>
Gets the names of both named and default LocalDB instances on the user’s workstation.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="ecb9f396-ac46-2166-05b0-bab37e242da5">GetVersionInfo</a></td><td>
Gets information for the specified SQL Server Express LocalDB version, such as whether it exists and the full LocalDB version number (including build and release numbers).</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="cc426a93-83a3-3d1a-1229-7f90368af88f">GetVersions</a></td><td>
Returns all SQL Server Express LocalDB versions available on the computer.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="089b0345-bd50-c1d5-3e94-1756e30aa277">IsInstalled</a></td><td>
Determines whether SQL Server Express LocalDB is installed on the computer.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="5c1d647f-9535-f4cf-0e49-70fbf5bfcb9e">ShareInstance</a></td><td>
Shares the specified SQL Server Express LocalDB instance with other users of the computer, using the specified shared name.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="13a8b5b7-5ce5-c9dc-7f8e-fb38c623302c">StartInstance</a></td><td>
Starts the specified SQL Server Express LocalDB instance.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="3eae0c04-0758-197e-ddd2-246841c80feb">StartTracing</a></td><td>
Enables tracing of API calls for all the SQL Server Express LocalDB instances owned by the current Windows user.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="1ab3386b-b757-8e85-c3b7-8d951a7336bb">StopInstance</a></td><td>
Stops the specified SQL Server Express LocalDB instance from running.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="3c6d4592-7337-6959-5ed7-41923db90ef6">StopTracing</a></td><td>
Disables tracing of API calls for all the SQL Server Express LocalDB instances owned by the current Windows user.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">ToString</a></td><td>
Returns a string that represents the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="0a1b2d3e-7829-d6c7-98aa-26a174d61341">UnshareInstance</a></td><td>
Stops the sharing of the specified SQL Server Express LocalDB instance.</td></tr></table>&nbsp;
<a href="#manager-class">Back to Top</a>

## Extension Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="50c63f62-3e3e-a35f-67a3-36aaa8e05529">CreateInstance</a></td><td>
Creates a new SQL Server Express LocalDB instance with the highest istalled version.
 (Defined by <a href="e271699e-867b-73a9-f14e-3ad67ffc29a1">Extensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="14d005d9-5fc9-88f2-37dc-ad77ada2b4f8">EnumerateInstances</a></td><td>
Gets the informations about both named and default LocalDB instances on the user’s workstation.
 (Defined by <a href="e271699e-867b-73a9-f14e-3ad67ffc29a1">Extensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")![Code example](media/CodeExample.png "Code example")</td><td><a href="dd97c7c8-f07d-968d-4e87-4bd630411e69">EnumerateVersions</a></td><td>
Returns all SQL Server Express LocalDB versions available on the computer.
 (Defined by <a href="e271699e-867b-73a9-f14e-3ad67ffc29a1">Extensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="f123e918-4b5a-e778-c0bf-6ca50ca8c1be">StopInstance(String)</a></td><td>Overloaded.  
Stops the specified SQL Server Express LocalDB instance from running.
 (Defined by <a href="e271699e-867b-73a9-f14e-3ad67ffc29a1">Extensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="b1a26fc5-0dbe-60d1-0d81-33c6e60cca45">StopInstance(String, Int32)</a></td><td>Overloaded.  
Stops the specified SQL Server Express LocalDB instance from running.
 (Defined by <a href="e271699e-867b-73a9-f14e-3ad67ffc29a1">Extensions</a>.)</td></tr></table>&nbsp;
<a href="#manager-class">Back to Top</a>

## See Also


#### Reference
<a href="5e04dee0-a2c8-5aa1-04ae-95a1020e02de">usis.Data.LocalDb Namespace</a><br /><a href="http://msdn2.microsoft.com/en-us/library/aax125c9" target="_blank">System.IDisposable</a><br />