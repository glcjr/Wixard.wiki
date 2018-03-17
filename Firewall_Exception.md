![](Images/fwexcep.png)

On this screen you enter Firewall Exceptions for your program.

With WixSharp you add these with this code
'''csharp
new FirewallException("MyApp") //file specific exception
                        {
                            //Scope = FirewallExceptionScope.any,
                            RemoteAddress = "127.0.0.1, 127.0.0.2, 127.0.0.3".Split(',')
}
'''

**Name** - The name to give the Firewall Exception. IN the above code, MyApp.

**Remote Address** - The address that you want to allow to communicate in/out of the network the user is on.

**Port** - The Port that traffic will be on that the firewall should allow through.

**Custom Firewall Elements** - This section allows you to add additional elements to the firewall exception besides those three.

**Label** - The Label for the custom element you're adding. For instance if Name was not offered you would put Name here.

**Value** - The value of the custom element you're adding. For instance if this was remote address, it would be 127.0.0.1, 127.0.0.2, 127.0.0.3
