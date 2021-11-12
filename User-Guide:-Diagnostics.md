Diagnostics
-----------

Thanks to the _Diagnostics_ section, you can collect custom data from your equipments, by making Netshot run specific commands on the devices (and possibly process the result).

Once the diagnostics are defined within Netshot, the commands are effectively executed, and the output is effectively collected by running a _Run diagnostics_ task. This can be done manually by scheduling this type of task, and this is, by default, automatic after a snapshot task.

After the data is saved in the database, it is possible to build [search](#devicesearch) and [dynamic group](#devicegroups) queries based on it. One may also create [compliance rules](#compliance) to check the diagnostic result.

Creating, deleting or modifying diagnostics requires _read-write & device commands_ permissions.

### Simple diagnostics

_Simple diagnostics_ consist of one command to execute in a specific mode of a certain type of device. The output of the command may be further processed by applying a search and replace regular expression.

To create a _simple diagnostic_, click the _Create diagnostics..._ button in the main toolbar, in the _Diagnostics_ tab. Then select _Simple diagnostic_ and fill in the required information. The _RegEx pattern_ and _Replace with_ fields are optional.

For example, assume you want to collect the reload reason of Cisco IOS devices. A way to collect this information is to look at the output of the show version command:

router1#show version Cisco IOS XE Software(...) router1 uptime is 2 days, 23 hours, 21 minutes (...) Last reload reason: Reload Command (...) Configuration register is 0x2102

Thus the following diagnostic may be added to execute the command and exact the interesting part:

<img src="https://user-images.githubusercontent.com/14115661/103447737-84fadf00-4c8f-11eb-9555-2d8de70c6e98.png" width="400"/>

Note the (?s) modifier in the regular expression: this will make .\* match all the lines before and after the interesting line, to remove them all.

### Javascript-based diagnostics

When simple diagnostics are not smart enough to properly collect some diagnostic information, _Javascript-based diagnostics_\>should bring all the needed flexibility.

A _Javascript-based diagnostic_ is a piece of Javascript code which must define a diagnose function which will be called by Netshot to run the diagnostic. This entry point will be called with the following parameters:

*   cli: an object to interact with the device through CLI.
    *   cli.macro(_macro_): use a macro to change mode as defined in the device driver.
    *   cli.command(_command_): sends a command to the device and returns the result.
*   device: an object to retrieve known information about the device.
    *   device.get(_attributeName_): get the current value of a known attribute.
*   diagnostic: an object to set the diagnostic result value.
    *   diagnostic.set(_value_): set the diagnostic result for the current device.
    *   diagnostic.set(_diagnosticName_, _value_): set the result of the diagnostic identified by its name.

For example, the following code retrieved the current OSPF routed-id from IOS-XR devices:

```javascript
function diagnose(cli, device, diagnostic) { 
  if (device.get("type") !== "Cisco IOS-XR") {
    return;
  }
  cli.macro("exec");
  var showOspf = cli.command("show ospf");
  debug("showOspf = " + showOspf);
  var routerId = showOspf.match(/Routing Process .\* with ID (\[0-9\\.\]+)/m); 
  routerId = routerId ? routerId\[1\] : "Unknown";
  diagnostic.set(routerId); 
}
```

To create a _Javascript-based diagnostic_, click the _Create diagnostics..._ button in the main toolbar, in the _Diagnostics_ tab. Then select _Javascript-based diagnostic_ and fill in the required information. The _Result type_ must be consistent with the value the script will be setting.
