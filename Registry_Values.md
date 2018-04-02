![](Images/regvalues.png)

With Wizard you can set Registry Variables with the setup. These are useful for storing information that you want your application to be able to retrieve later.
In WixSharp you would create a Registry Value like so

```csharp
new RegValue(fullSetup, RegistryHive.LocalMachine, "Software\\My Company\\My Product", "Message", "Hello"),
```

In the above fullSetup is a feature which is optional and not currently available in Wizard. You can however add it in the editor after the script is created.
The Root is LocalMachine
Name is "Software\\My Company\\My Product"
Key is Message
Value is Hello

So on this screen you would enter the following:

**Name** - This is the name of the Registry Variable to create

**Key** - This is the key to be placed under the Name.

**Value** - Finally the value of the key that you want to store.

**Root** - Finally you need to tell it where in the registry you want your variable to be stored. Current User is default.

![](Images/rvroot.png)

**Win64** - Whether this should only be installed on a 64 bit system or not

**Never Overwrite** - If it already exists should it replace the value stored there

**Force Create** - Should it force the installer to create the Registry Value

**Force Delete** - Should it make the installer delete when an installation occurs.