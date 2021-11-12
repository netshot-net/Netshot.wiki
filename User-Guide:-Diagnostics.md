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

Policy, rule and compliance
---------------------------

The purpose of the _Compliance_ section is to keep your devices in a mastered state: any device not conforming to your own policies will be flagged so you can act and fix it.

*   _Software rules_ keep track of the running software versions of your devices.
*   _Hardware rules_ keep track of the hardware components in use in your network.
*   _Configuration policies and rules_ check the other attributes of the devices.

Once the rules are defined within Netshot, the status of a device is refreshed by running a _Check compliance_ task. This can be done manually by scheduling such a task, and anyway this is automatic after snapshot and diagnostic tasks, to ensure that a device becoming not compliant after a configuration change is immediately flagged.

The software compliance status can be seen in the [Compliance](#devicecompliance) tab of the device view, or at the global level in the [Software compliance report](#reports).

Creating, deleting or modifying policies or rules requires _read-write_ permissions.

### Software rules

The _software rules_ are simple rules which assign a level (Gold, Silver or Bronze) to a device, depending on its software version. The software version of a device, which can be seen in the [General tab](#deviceinfo) of the device view, is written by the device driver during the snaphots.

*   A _Gold_ level means the device is fully compliant with the software strategy.
*   A _Silver_ level means the running software version is fine, but not the best choice.
*   A _Bronze_ level means the running software version should be rolled out soon.

When evaluating the software compliance status of a device, the rules are processed in order (from top to bottom as seen in the _Software version compliance_ table). The first rule whose criteria match the device's properties assigns its level to the device, and the process stops here.

If no rule is matched, then the device is non compliant.

To create a software rule, go to the _Compliance_ main page, select the _Software_ section then click on the _+_.

*   You can associate the rule with a specific device group, or to all devices.
*   You can select a device type (i.e. driver) or apply to all types.
*   In _Device family_, enter a string to be found in the device family. If you check the _RegExp_ box, the string will be interpreted as a regular expression, for more flexibility.
*   If you want to define your software versions based on precise hardware part numbers, you can use the _Part number_ field to restrict the match to devices containing this piece of hardware. If you check the _RegExp_ box, the string will be interpreted as a regular expression.
*   In _Version_, enter a string to be found in the software version field of the device. If you check the _RegExp_ box, the string will be interpreted as a regular expression, for more flexibility.
*   Eventually, select the level that will be assigned to any device matching all the criteria defined above.

You can reorder the rules by dragging and dropping a line in the _Software version compliance_ table.

### Hardware rules

_Hardware rules_ aim at following up the support status of the hardware components of devices. An hardware rule defines the end of sale and end of life (end of support) dates for a specific part number. To evaluate the hardware support status of a device, Netshot selects the earliest date for end of sale, and for end of life among the contained cards (hardware modules).

To create an hardware rule, go to the _Compliance_ page, select the _Hardware_ section, and click on _+_ to add the rule.

*   You can select a specific group the rule will apply to, or any group.
*   You can select a specific device type (i.e. driver) for the rule, or any type.
*   You can enter a _Device family_, string to be looked in the family assigned by the driver. If you check the _RegExp_ box, the string will be evaluated as a regular expression.
*   You have to enter a _part number_, to find modules (as populated by the driver during snaphots).
*   If all the previous criteria match for any module contained in the device, the end of sale and end of life dates will be assigned to the device, unless an earlier date is already assigned. You can let one of the two dates empty.

### Configuration policies and rules

Apart from _software_ and _hardware_ rules, you can create advanced rules that will check the configuration or other attributes of the devices.

First you need to create a _policy_, which will contain the actual rules. A policy applies to a group of devices. If you want to assign a policy to all devices, just create a dynamic group without criteria, so it will contain all devices.

To create a policy, click on the _Create policy..._ button in the main toolbar. To edit or delete a policy, select it first, the buttons will appear.

Once you have the policy, select it and click on the _+_ button to add a rule. Note that the new rule is disabled by default, you have to edit it to enable it.

To edit a rule, select it and click on the _Edit_ (wrench icon) button. You can enable or disable it, and add exemptions. To add an exemption, enter the name of the device in the search field, select the device among the results, select the end-of-exemption date, and click on the arrow button.

A rule will check the device attributes and return one of the following:

*   `CONFORMING`: the device conforms to the policy.
*   `NONCONFIRMING`: the device doesn't conform to the policy.
*   `NOTAPPLICABLE`: the rule doesn't apply to the device.
*   `DISABLED`: the rule is currently disabled.
*   `EXEMPTED`: there is an exemption for this device and this rule.
*   `INVALIDRULE`: this could happen if a rule script has syntax errors.

There are two types of rules: text-based (or regular expression) rules and script-based (Javascript) rules.

#### Text-based rules

Text-based rules just check that a specific attribute of the device (most of the time, the running configuration) matches some text, or a regular expression.

<img src="https://user-images.githubusercontent.com/14115661/105580550-44255000-5d8d-11eb-885f-37a76f387990.png" alt="Text-based rule" width="450"/>

*   Select the type of device (the driver). For devices of another type, the result of the rule checking will be NOTAPPLICABLE.
*   Select the field to check. This depends on the selected type of device.
*   The context is a hierarchy of regular expressions to find a specific block within the text attribute .
*   The identified blocks will have to match the text provided in the main textbox.
*   This text can be interpreted as a regular expression by checking the relevant box.

For example, in Cisco IOS if you want all interfaces to have a description, define a rule as follows:

*   Device type: _Cisco IOS and IOS-XE_
*   Field: _Running configuration_
*   Context: ^interface .\*
*   _All blocks_
*   Text (Regular expression): ^ \*description .+
*   _The text must exist_

Other example, in IOS-XR, if you want all GigabitEthernet interfaces of OSPF to be configured as point-to-point:

*   Device type: _Cisco IOS-XR_
*   Field: _Configuration_
*   Context:
    
    ^router ospf .\* ^ \*area .\* ^ \*interface GigabitEthernet.\*
    
*   _All blocks_
*   Text (Regular expression): (?m)^ \*network point-to-point$ ((?m) is to enable the multiline mode in the regular expression)
*   _The text must exist_

#### Script-based rules

The script-based rules are Javascript or Python code.

Click on _Edit the script..._ to open up the code editor. While you are writing your script, you can test it on a specific device by selecting a device at the bottom of the editor and clicking on _Test..._. Click on the underlined result to see the logs.

Here is a basic (and useless) Javascript rule, which will set all devices compliant:

```javascript
function check(device) { 
  return CONFORMING; 
}
```

The function check(_device_, \[_debug_\]) must exist in the code, this is the entry point, which will be called whenever the device must be validated by the rule.

*   _device_ is an object to access data of the device being checked, and some util functions.
    *   device.get(_attribute_) allows you to retrieve an attribute of the device, so you can make further validation on it. The attribute can be of:
        *   "type", the driver of the device.
        *   "name", the name of the device.
        *   "family", the family of the device.
        *   "managementDomain", the management domain of the device (0.16.3).
        *   "location", the location of the device.
        *   "contact", the contact for the device.
        *   "softwareVersion", the OS version of the device.
        *   "serialNumber", the main serial number of the device.
        *   "networkClass", the class of the device (e.g. ROUTER, SWITCH, FIREWALL, etc.).
        *   "virtualDevices", an array of names of the vitual devices embedded in this device (e.g. the list of VDC names for a Cisco Nexus device).
        *   "vrfs", an array of names of the VRFs configured on the device.
        *   "interfaces", the list of interfaces of the device.
        *   Any other attribute name defined by the [driver](#devicedrivers) of the device.
    *   device.get(_attribute_, _otherDevice_), where _otherDevice_ is either the ID or the name of another device, will retrieve for you the given attribute value from the specified device instead of the current device. By using this feature, you can compare configurations between devices.
    *   device.nslookup(_host_) will return a DNS resolution (either direct or reverse) of the passed name.
    *   device.findSections(_configuration_, _section_), where _text_ is a String and _section_ is a Javascript RegExp object, will find in _configuration_ all lines matching _section_, and will return them along with their content, i.e. following lines which are more indented.
*   debug(_message_) is a function that you can call to log debug messages. These messages will appear in the logs of the _Check compliance_ task.

The check function must return one of the following special values:

*   CONFORMING
*   NONCONFORMING
*   NOTAPPLICABLE

You can also return the same value along with a text message, that would appear in the device compliance status, mainly to indicate why the device was not compliant:

```javascript
return {
  result: NONCONFORMING,
  comment: "VTY ACL not applied"
};
```