![](Images/wixelements.png)

On this screen you can add just about anything that you want to your Setup. It creates elements that Wix can understand to do different things.

In Wixsharp the code for this looks like this
```csharp
productElement = document.Root.Select("this is the xmlroot");
productElement.Add(new XElement("This is the name",
new XAttribute("ID", "This is the id"),
new XAttribute("Title", "This is the title"),
new XAttribute("Value", "This is the value"),
new XAttribute("Absent", "This is absent"),
new XAttribute("Level", "This is level")));
```

**XMLRoot** - The XMLRoot of the element to be created.

**Name** - The Name to give this element

**ID** - TUnique identifier of the element

**Title** - Short string of text identifying the

**Value** - The value to give this element,

**Absent** -  	This attribute determines if a user will have the option to set a element to absent in the user interface. This attribute's value must be one of the following:

allow
    Allows the user interface to display an option to change the element state to Absent. 
disallow
    Prevents the user interface from displaying an option to change the element state to Absent

**Level** - Sets the install level of this element. Usually the default is 1 with Wix 

**Guid** - The guid that is assigned to this element.

**Custom Elements** - The ability to add a custom element to your wix element

**Custom Label** - WHat to assign this element for a label

**Custom Value** -  The value to be entered