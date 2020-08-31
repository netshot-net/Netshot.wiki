Overview
--------

Netshot is a network device manager.

With Netshot, you can:

*   Have an operational inventory of your devices.
*   Backup device configurations.
*   Track the changes on your network.
*   Track the IP and MAC addresses of your network devices.
*   Track software versions of your devices.
*   Track the hardware support of your devices.
*   Track the conformance of your devices, based on best-practice or customized policies and rules.
*   Script changes on your devices.
*   Use the REST API to interact with Netshot from other components or applications.

Many of the most used network devices in the world are supported out-of-the-box and you can easily add your own drivers - this is a simple script file to write.

### Main interface

Netshot is available through a Web application GUI.

First you have to authenticate. The [authentication settings](#authentication) must have been defined by the administrator. If nothing has been done since the setup of the database, the default account is netshot/netshot.

![Login box](img/login.png)

Once logged in, you can start using Netshot. A the top of the page is the main button bar, which allows you to navigate between the sections.

Click on your login at the right of the page to see your current permission level. You can also change your password (if using a local account) from this dialog.

Devices
-------

Using the Devices section, you can browse the devices that Netshot manage, search for them or their data, start tasks to refresh their status or configure them, etc.

A _device_ is a network equipment as seen by Netshot. Which type of device is supported or not by Netshot (vendor, family, collected data, automatic discovery and snapshots) depends entirely on the loaded [device drivers](#devicedrivers).

### Adding devices

Before adding any device, you must have created the required [credential sets](#credentials) in the Admin page. You must have a read-write role to be able to add devices.

To add a single device:

*   On the Devices page, click on _Add device..._.
*   Select the proper [domain](#devicedomain) for the device.
*   Enter the IP address of the device (or a name that the DNS engine on the Netshot server can resolve).
*   If you check the _Autodiscover device type_ box, Netshot will start with some SNMP requests to guess which type of device it is talking to, in which case you must have declared a valid SNMP credential set. Otherwise you have to select yourself the type of device so Netshot knows which "language" to speak when talking to the device.
*   Once the type of device is discovered (either manually or by SNMP polling), the proper driver is assigned, and Netshot will start a _Snapshot_ task, to capture information about the device (including the current configuration).
*   If you check the _Override connection settings_ box and enter an IP address, an SSH or a Telnet TCP port, these settings will be used to connect to the device rather than the primary management address. This allows for connection through a port redirection proxy for example.
*   By default, Netshot will try and use the globally defined [credential sets](#credentials). Starting with Netshot 0.7.0, you can provide device-specific credentials by selecting _Specific SSH account_, _Specific SSH Key_ or _Specific Telnet account_.

To add a bunch of devices:

*   On the Devices page, click on _Add device..._ drop down menu, _Scan subnet(s) for devices..._
*   Select the proper [domain](#devicedomain) for these devices.
*   Enter the list of IP addresses (e.g. 1.2.3.4) or IP subnets (e.g. 1.2.3.0/24), one by line and click on _Scan_.
*   Netshot will poll each of the IP addresses using the known SNMP credential sets for the domain, and create devices based on the SNMP responses.

### Searching for devices

You can simply find devices based on their name (or virtual name, e.g. VDC), or their IP address: just type it in the _Search..._ box and type Enter.

To remove the filter, click on the _Clear_ (cross) button.

You can also build advanced searches. Open the _Advanced search_ dialog, and use the buttons to write a logical search string. Note that by selecting a type of device, you can filter on the device fields which are specific to this type.

### Device groups

You can create _groups_ of devices.

You must have a read-write role to be able to add, edit or remove groups.

*   You can use groups to easily find/filter your devices.
*   You can create tasks to run over groups, instead of creating individual tasks.
*   When creating [policies](#compliance), you have to select a target group.
*   Some of the [reports](#reports) break down data based on the groups.

To create a group, click on _Add devices..._ drop down menu, and then on _Add a group..._ When creating a group, you select the type of group, either static or dynamic (this can't be changed later). Then edit the group to start adding devices.

Select a group by clicking it in the group tree. The device list will be refreshed, and will display only the devices contained in the selected group. When a group is selected, the _Edit_ and _Delete_ buttons appear.

A _static_ group needs each device to be manually selected and added. A _dynamic_ group is based on a [search](#devicesearch) logical expression. Dynamic groups are automatically refreshed whenever they are edited or devices change.

You can arrange your groups in a hierarchy: enter a folder path, e.g. `Backbone A/Core devices/P routers`. This will only affect only how groups will be displayed in the Devices page.

If you check the _Hide this groups in reports_ box, the group can be used as any other group to filter devices or to apply compliance policies, but it won't appear in the reports.

You can delete a group, by clicking on the _ad hoc_ button. Any associated policy or scheduled task would be deleted as well.

### Device information

Click on a device in the left-hand side list to display it.

![Device general information](img/device_general.png)

The _General_ tab gives the following information:

*   _Name_: the hostname of the device, captured by the driver during snapshots.
*   _Management IP_: the IP address used by Netshot to access the device.
*   _Management Domain_: the management domain the device belongs to.
*   _Location_: the physical location of the device, captured by the driver during snapshots (it is often the SNMP location).
*   _Contact_: the person or service to contact about the device, captured by the driver during snapshots (it is often the SNMP contact).
*   _Network Class_: the category of equipment, among ROUTER, SWITCH, FIREWALL, LOADBALANCER, etc. as set by the driver during snapshots.
*   _Device Type_: the type of equipment, i.e. the driver used to talk with the device. This cannot be changed without deleting the device.
*   _Family_: the subtype of equipment, set by the driver during snapshots.
*   _Software Version_: the version of OS for this equipment, set by the driver during snapshots.
*   _Serial Number_: the main serial number of the device.
*   _Creation Date_: when the device was created in Netshot (and the login who did it).
*   _Last Change_: when the device was last modified (by a snapshot, or manually edited).
*   _Comments_: free text set by manually editing the device, or by a device script.
*   _Member of_: the groups the device belongs to.
*   And additional fields, set at the device level by the specific driver.

The _Interfaces_ and _Modules_ tabs are populated by the device driver during snapshots. The accuracy of this information will depend on how the specific driver for this device is coded and what be understood using the CLI of the device.

### Configuration history

The _Configurations_ tab gives the history of configurations of the device.

![Configuration changes](img/device_config_changes.png)

Which items are contained by a configuration is defined by the device driver. Any information that may change over the time, and which changes are important to track should be stored there.

Click on a date to see the content of the configuration. Click on the _Compare_ button to display the differences between two successive configurations, in a new window (ensure your browser is not blocking popups). Items of the configuration defined as _comparable_ in the device driver are automatically compared and differences are displayed. You can navigate through successive changes by using the _Previous_ and _Next_ buttons at the top of the window. You can also compare two non-successive configurations: drag and drop the date of the two configuration entries onto the _Drop to Diff_ targets on the right-hand side of the panel. Then click on the _Compare_ button that should have appeared.

![Differences between two configurations](img/device_config_diff.png)

Long text configuration items, like full running configuration of a Cisco IOS device, can be displayed in a new window by clicking on the _View_ link, or can be directly downloaded as a file by using the _Download_ link.

### Device properties

You can edit some of the properties of the device by clicking on the _Edit_ button (wrench icon) in the device view toolbar.

You must have a read-write role to be able to edit devices.

*   _Name_: the name of the device can't be edited, it is filled by the device driver during snapshots.
*   _IP address_: the management IP address of the device, used by Netshot to access it. You can change it if for some reason Netshot should use another IP address to administrate the device.
*   _Domain_: the [management domain](#devicedomain) the device belongs to.
*   You can select which credential set(s) should be used to access the device. If several sets are selected, they will be tried in turn until one works.
*   _In case of failure, also try all known credentials_: if you check this box, and Netshot can't connect to the device using the selected credential set(s), other ones will automatically be tried in turn, if they are associated with the same management domain or with no domain at all.
*   _Override connection settings_: check this box and fill any of _IP_, _SSH port_ or _Telnet port_ to force Netshot to connect to the device via an alternate IP or port.
*   _Specific SSH account_, _Specific SSH key_ and _Specific Telnet account_: select one of these options, and fill in the corresponding text boxes, to provide specific credentials for this device (instead of using the globally defined credential sets).
*   You can store some free-form text in the _Comments_ box.

You can disable a device, by clicking on the relevant button in the device toolbar. No snapshot task will be executed over a disabled device. Click again on the button to enable the device back.

### Snapshots

Scheduling snapshot tasks requires _read-write_ permissions.

During a snapshot task, Netshot connects to the device (either by SSH or Telnet, depending on the available credentials, and also on what the specific [driver](#devicedrivers) supports.

Once connected to the device, Netshot delegates all the snapshot work to the driver.

![Scheduling a device snapshot](img/device_takesnapshot.png)

*   To force a snapshot, click on the _Snapshot_ button in the device view toolbar.
*   As with any other [task](#tasks), you can schedule repeating snapshots.
*   You can also schedule or run snapshots onto groups of devices. To do so, click on the _Schedule task..._ button in the main application toolbar.
*   If the device supports the sending of specific SNMP traps or syslog messages whenever its configuration changes, and assuming the driver supports it too, then Netshot can detect the change and will schedule a snapshot to be automatically taken a few minutes later. The requirements:
    *   The device must be configured to send traps or syslog messages to Netshot.
    *   The [SNMP trap receiver](#snmptrapreceiver) or the [Syslog server](#syslogserver)must be enabled in Netshot.

Device diagnostics
------------------

The _Diagnostics_ tab of the device view displays the current diagnostic results, as they were collected during the last _Run diagnostics_ task on this equipment.

The diagnostics themselves must be defined in the [Diagnostics](#diagnostics) main page.

![Device diagnostic results](img/device_diagnostics.png)

*   The _Name_ column displays the name of the diagnostic.
*   The _Value_ column displays the last collected value of the given diagnostic.
*   The _First seen_ column gives the date when this value was got for the first time.
*   The _Last seen_ column gives the date when the value was got for the last time (thus the last time the diagnostics were run on the device).

A _Run diagnostics_ task is by default automatically scheduled after snapshot tasks, which should collect the up-to-date diagnostic results. You can force a diagnostic task to run and refresh the diagnostic values on the given device by clicking the _Run diagnostics on this device_ button.

### Device compliance

The _Compliance_ tab of the device view gives the compliance status of the device. The policies are defined in the [Compliance](#compliance) main page.

![Device compliance](img/device_compliance.png)

There are several compliance parts:

*   Software compliance: the device will be flagged as Gold, Silver or Bronze level, if a software rule matches or non compliant if there is no match.
*   Configuration compliance: the table will give the result of each rule when the compliance check was lastly executed for the device.
*   Hardware compliance: this gives the computed end of sale and end of life dates.

The compliance status of a device is automatically refreshed after each snapshot however you can force it to be reevaluated by clicking on the _Recheck compliance_ button and starting the task. This requires read-write role.

### Device tasks

In the _Taks_ tab of the device view, you can see the last tasks related to the device. You can see the details of a finished task, including its logs, and cancel a scheduled task before it is actually executed.

### Selecting multiple devices

You can select multiple devices in the device list on the left:

![Selecting multiple devices](img/device_multiple.png)

*   Select a first device, then press the Shift key while clicking on a second device to select all devices between these two ones.
*   Select a first device, then press the Ctrl key while clicking on a second device to select just these two devices.
*   Click on the _Select all devices_ button (just below the _Search_ box) to select all the devices currently displayed in the device list.

When you select several devices in the device list, you get the _Multiple devices selected_ panel in the right. There you can do actions that will apply to all selected devices. However you should note that applying actions to a very high number of devices (e.g. several hundreds or thousands) can be quite slow.

When scheduling a script to be run over several devices, you have to select the device type (driver) your script refers to. Only devices of this selected type, among the ones you've selected, will actually be processed.

Starting actions on multiple devices requires _read-write & device commands_ permission level.

### Running a script

Device scripts allows you to program commands to be sent to a device or a set of devices. The scripts are written in Javascript language, which is well documented over the Internet. Passing simple commands to a network equipment can be done with a few lines only, and doesn't require real programming skills.

To run a script over a device, click on the _Run script_ icon in the device toolbar.

![Running a script](img/device_runscript.png)

Running scripts requires _read-write & device commands_ permissions. Obviously, you have to be very cautious with the commands you run over your network devices. Netshot won't check anything, it will simply execute what you write, even if this breaks the target device.

*   The _Run script_ dialog contains a simple Javascript code editor, where you have to put your Javascript code, that will be executed over the target device.
*   Once you have written your script, and before starting the task, you can save the script as a template, so you can load it later if you want to run the same script again. Note that script templates are stored linked to the device driver, so depending on the type of device you are working on you will only see the relevant script templates. Use the _Save_ and _Load_ buttons on the left of the code editor to load or save script templates.
*   As with any other task, you can start it immediately, or schedule it for a late execution or as a repeating event. To do so, click on _Start as soon as possible_, this will expand and you will be able to select advanced scheduling options.

The entry point in the script is the run function. This is what Netshot will call, with the following parameters:

*   cli: an object to interact with the device through CLI.
    *   cli.macro(_macro_): use a macro to change mode as defined in the device driver.
    *   cli.command(_command_): sends a command to the device and returns the result.
*   device: an object to change device's attributes.
    *   device.set(_attributeName_, _attributeValue_): change device's attributes, either standard or driver-specific attributes.

For example, the Cisco IOS driver defines the configure macro which brings you to the _configure_ well-known mode, where you can enter configuration commands that will apply to the running configuration. It also defines the end macro to quit the _configure_ mode, and the save macro to copy the running to the startup configuration. Thus to change the description of interface GigabitEthernet0/0/16, run the following script:

```javascript
function run(cli, device) {
	cli.macro("configure");
	cli.command("interface GigabitEthernet0/0/16");
	cli.command("description New description");
	cli.macro("end");
	cli.macro("save");
}
```

The following script gets the actual OSPF router-id and writes it into the device comments:

```javascript
function run(cli, device) {
	cli.macro("enable");
	var protocols = cli.command("show ip protocols");
	var idPattern = /Routing Protocol is "ospf(.|\r|\n)+? Router ID ([0-9\.]+)/;
	var match;
	if (match = idPattern.exec(protocols)) {
		var rid = match[2];
		device.set("comments", "OSPF Router ID = " + rid);
	}
}
```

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

![A simple diagnostic example](img/diagnostics_simple_example.png)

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

function diagnose(cli, device, diagnostic) { if (device.get("type") !== "Cisco IOS-XR") { return; } cli.macro("exec"); var showOspf = cli.command("show ospf"); debug("showOspf = " + showOspf); var routerId = showOspf.match(/Routing Process .\* with ID (\[0-9\\.\]+)/m); routerId = routerId ? routerId\[1\] : "Unknown"; diagnostic.set(routerId); }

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

![Text-based rules](img/compliance_textrule.png)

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

The script-based rules are Javascript code.

Click on _Edit the script..._ to open up the Javascript editor. While you are writing your script, you can test it on a specific device by selecting a device at the bottom of the editor and clicking on _Test..._. Click on the underlined result to see the logs.

Here is a basic (and useless) rule, which will set all devices compliant:

function check(device) { return CONFORMING; }

The function check(_device_, \[_debug_\]) must exist in the code, this is the entry point, which will be called whenever the device must be validated by the rule.

*   _device_ is an object to access data of the device being checked, and some util functions.
    *   device.get(_attribute_) allows you to retrieve an attribute of the device, so you can make further validation on it. The attribute can be of:
        *   "type", the driver of the device.
        *   "name", the name of the device.
        *   "family", the family of the device.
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

return { result: NONCONFORMING, comment: "VTY ACL not applied" };

Reports
-------

The _Reports_ section gives an overview of the network status by aggregating data collected by the other modules.

### Configuration changes

The _Configuration changes_ report shows the configuration changes detected by Netshot over the last hours or days, or on a precise day.

![Configuration changes](img/report_changes.png)

Note that the change date/time is the moment when Netshot took the snapshot, not the precise time of the change itself. Even if the snapshot was automatically taken after a detection of the change, it occurred several minutes after the actual change. Also, if several changes were made to the configuration of the devices within a few minutes, Netshot probably saw a single change only.

### Device access failures

The _Device access failures_ report lists the devices which haven't been successfully backed up by a snapshot task for the last X days, where X can be selected using the numeric field (3 by default). Change the number of days and click the _Update_ button to refresh the list.

The disabled devices are excluded from the list.

The purpose of this report is to easily identify which devices are not responding to Netshot snapshot attempts anymore.

### Configuration compliance

This report gives the compliance percentage for device groups. A device is flagged as non compliant so long as it doesn't pass at least one rule.

If you click on a group, you'll see the list of non conforming devices.

If a [group of devices](#devicegroups) doesn't appear in the compliance reports, this is probably because it was marked as _hidden_. Edit it in the [Devices](#devices) section to change this.

### Software compliance

This report will give you, for each group of devices, the percentage of Gold, Silver, Bronze and non compliant devices, resulting from the software rules defined in the [Compliance](#compliance) section.

Click on a category in the legends to display the matching devices at the bottom of the page.

### Hardware support status

This report will give the trend of hardware support with time. This is based on end of sale and end of life dates that you have defined for part numbers in the [Compliance](#compliance) section. When an hardware module becomes end of sale (or life), any device with such a module becomes itself end of sale (of life). The graph in the _Hardware support_ report gives the number of end of sale and end of life devices, increasing with time. The milestones (dates when bunches of devices become end of sale or life) are listed below the table. If you click on the number of devices, you'll get the actual corresponding devices.

### Data export

You can export data collected by Netshot into an Excel file.

The options are self-explanatory. Click on _Download the result_ to generate and get the file. The generation of the file could take a few minutes if there are many devices in the database.

Tasks
-----

In the _Tasks_ section, you can see the current tasks, and also schedule global tasks.

You can see the _running_, _scheduled_ (waiting), _succeeded_, _failed_, _cancelled_ tasks, by clicking on the proper tab. For the passed tasks, today's tasks only are displayed by default, but you can select another day to see the history.

Click on the first button to refresh the list of tasks.

You can schedule a global task by clicking on _Schedule..._ in the main toolbar.

If you want to look at the task history of a specific device, you can see it in the _Task_ tab of the device in the [Devices](#devices) view.

Administration
--------------

### Netshot configuration file

Some global options can be configured in the _Netshot configuration file_.

When started, Netshot will try to find and read a file called netshot.conf in the current directory, then /etc/netshot.conf if the first one wasn't found. If this file is not found at all, Netshot won't start.

In the configuration file, each line must be of the form:

_parameter_ = _value_

If a line starts with #, it will be ignored.

Netshot needs to be restarted after a change to the configuration file so the new parameters are taken into account.

#### Logging configuration

*   `netshot.log.file = /var/log/netshot/netshot.log`: sets the location and name of the main Netshot log file. Log files will be automatically rotated (see next settings). The default is netshot.log (current directory).
*   `netshot.log.file = CONSOLE`: for debugging purpose, lets Netshot output its logs directly to stdout.
*   `netshot.log.maxsize = 1`: sets the maximum size of the log file to 1MB. The default is 2. The log file will rotated when reaching this size.
*   `netshot.log.count = 10`: sets the number of log files to keep. The default is 5.
*   `netshot.log.level = INFO`: sets the global level of logs to send to the file. The default is WARN. The possible values are OFF, ERROR, WARN, INFO, DEBUG, TRACE, ALL. Changing this level might create lots of logs.
*   `netshot.log.class._ClassName_ = DEBUG`: sets the log level of a specific class ClassName to a custom level. This obviously requires some knowledge of the Netshot internal code.
*   `netshot.log.audit.file = /var/log/netshot/audit.log`: enables logging of audit-related messages (authentication, authorization) to the given file. Setting the audit level to something like INFO is also required.
*   `netshot.log.audit.level = INFO`: sets the logging level of audit-related messages.
*   `netshot.log.syslog1.host = 10.0.16.16`: enables remote logging (syslog) to the specified host. Increment the number, e.g. syslog2, syslog3, etc. to configure several syslog destinations.
*   `netshot.log.syslog1.facility = LOCAL7`: sets the Syslog facility to use for the syslog server.

#### Database configuration

*   `netshot.db.url = jdbc:mysql://server/netshot01`: sets the URI to access the Netshot database.
*   `netshot.db.username = user1`: sets the username to be used to access the database.
*   `netshot.db.password = pass1`: sets the password to be used to access the database.
*   `netshot.db.encryptionpassword = netshot`: sets the password used to encrypt sensible data (such as credentials) in the database.

#### Embedded HTTP server

*   `netshot.http.ssl.keystore.file = /usr/local/netshot/netshot.jks`: sets the location of the keystore containing the SSL certificate for the embedded HTTPS server. The default is netshot.jks in the current directory. Netshot can't start without this file.
*   `netshot.http.ssl.keystore.pass = pass2`: sets the password of the keystore containing the SSL certificate for the embedded HTTPS server. The default is netshotpass.
*   `netshot.http.baseport = 9443`: sets the TCP port of the embedded HTTPS server. The default is 8443.

#### Syslog server

The embedded Syslog server listens for Syslog messages to detect when changes are made on devices.

*   `netshot.syslog.port = 1514`: sets the UDP port to listen Syslog messages on. The default is 514, which requires root permissions under Linux.
*   `netshot.syslog.disabled = true`: disables the embedded Syslog server. It is enabled by default

You can choose to make Netshot listen for Syslog on port 1514 (non root user) and use iptables to rewrite the destination port. See the installation guide.

#### SNMP trap receiver

The embedded SNMP trap receiver listens for SNMP traps to detect changes on devices.

*   `netshot.snmptrap.port = 1162`: sets the UDP port to listen SNMP traps on. The default is 162, which requires root permissions under Linux.
*   `netshot.snmptrap.community = public`: sets the SNMP community of the traps sent to Netshot for change detection. The default is "NETSHOT".
*   `netshot.snmptrap.disabled = true`: disables the embedded SNMP trap receiver. It is enabled by default

You can choose to make Netshot listen for SNMP traps on port 1162 (non root user) and use iptables to rewrite the destination port. See the installation guide.

#### User authentication

*   `netshot.aaa.radius1.ip = 1.2.3.4`, `netshot.aaa.radius1.authport = 1812`, `netshot.aaa.radius1.secret = MyKey#1`: defines the first RADIUS server to be used for user authentication.
*   You can define up to 3 RADIUS servers.
*   `netshot.aaa.radius1.timeout = 10`: defines the timeout value (in seconds) for the first RADIUS server. The default is 5 seconds.
*   `netshot.aaa.radius.method = mschapv2`: sets the RADIUS method to MSCHAPv2 (this is the default). The other options are:
    *   `netshot.aaa.radius.method = pap`: PAP.
    *   `netshot.aaa.radius.method = chap`: CHAP.
    *   `netshot.aaa.radius.method = eap-md5`: EAP-MD5.
    *   `netshot.aaa.radius.method = eap-mschapv2`: EAP-MSCHAPv2.
*   `netshot.aaa.maxidletime = 1200`: sets the maximum idle time for a logged in user, after which he/she will be disconnected. In seconds. The default is 1800.

#### Drivers

*   `netshot.drivers.path = /usr/local/netshot/drivers`: defines a directory where to look for additional [device driver](devicedrivers) files. By default, Netshot will only use the embedded drivers (in .jar file).

#### Snapshots

*   `netshot.snapshots.dump = /usr/local/netshot/configs`: defines a directory where to save device configurations after each snapshot task. By default, no directory is device, so no dump will be done.
*   `netshot.snapshots.auto.interval = 16`: sets the time (in minutes) to wait after a change is detected on a device, before starting a snapshot. The default is 10 minutes.
*   `netshot.snapshots.auto.anyip = true`: tells Netshot to look at non-management IP addresses to identify a device sending a trap or a Syslog message, when the source IP address of the message is not a known management IP address in Netshot. This feature is disabled by default.
*   `netshot.snapshots.binary.path = /var/local/netshot`: defines a directory where to save binary files extracts from devices (for drivers which support this format).

#### General

*   `netshot.tasks.threadcount = 16`: the number of tasks that can be executed concurrently. The default is 10.

#### CLI, SSH and Telnet

*   `netshot.cli.telnet.connectiontimeout = 5000`: the maximum time to establish a Telnet session with a device (in milliseconds).
*   `netshot.cli.ssh.connectiontimeout = 5000`: the maximum time to establish a SSH session with a device (in milliseconds).
*   `netshot.cli.ssh.kexalgorithms = diffie-hellman-group16-sha512,diffie-hellman-group14-sha256`: a comma-separated list of Key Exchange algorithms for SSH connections to the devices.
*   `netshot.cli.ssh.hostkeyalgorithms = rsa-sha2-256,rsa-sha2-512,ssh-rsa,ssh-dss,ecdsa-sha2-nistp256`: a comma-separated list of host key algorithms for SSH connections to the devices.
*   `netshot.cli.ssh.ciphers = aes192-cbc,aes256-gcm@openssh.com`: a comma-separated list of symmetric encryption algorithms for the SSH connections to the devices.
*   `netshot.cli.ssh.macs = hmac-sha2-256-etm@openssh.com,hmac-sha2-512-etm@openssh.com`: a comma-separated list of MAC algorithms for the SSH connections to the devices.

### Authentication

Netshot supports both local and remote accounts. Local means the authentication process stays local to Netshot (the user is stored in the local database) while remote means that authentication is delegated to a RADIUS server.

When an user tries to log into Netshot, Netshot first looks for a _local_ account in the database. If the local account exists, it checks the password and accepts or denies the user based on that, with the assigned permission level. If the local account doesn't exist, and at least one RADIUS server is configured, Netshot will try a RADIUS challenge. If RADIUS fails, then the user is rejected. If it succeeds, the user is allowed as visitor by default. If the RADIUS response contains a Service-Type attribute equals to _AdministrativeUser_ (well known value), then the user is allowed as admin. If the Service-Type attributes equals to _OutboundUser_ then the user gets read-write and device command permissions. If the Service-Type attribute equals to _NASPromptUser_ then the user gets read-write permissions. However if the user exists in the database as _remote_ user, and has been successfully authenticated by RADIUS, then the permission level locally assigned to the account will override the RADIUS-provided level.

To enable local authentication, simply create _local_ accounts in the Admin page.

*   Users with _visitor_ permissions may only see the content of Netshot, then cannot change anything.
*   Users with _read-write_ permissions may see, create, edit, delete everything, schedule tasks, but they cannot create, edit or create device scripts and diagnostics, nor touch to the items from the Admin tab.
*   Users with _read-write & device commands_ permissions may also alter scripts and diagnostics.
*   Users with _admin_ permissions may do everything.

To enable RADIUS authentication, you have to declare the server(s) in the Netshot configuration file. You can have up to 3 servers. They will be tried one by one until one responds. For instance:

netshot.aaa.radius1.ip = 1.2.3.4 netshot.aaa.radius1.authport = 1812 netshot.aaa.radius1.secret = MyKey#1 netshot.aaa.radius2.ip = 1.2.3.5 netshot.aaa.radius2.authport = 1812 netshot.aaa.radius2.secret = MyKey#1

See the [configuration section](#aaaconf) for more details.

### Device domains

When adding a device to Netshot, you must associate it with a _management domain_. A management domain defines a set of parameters that will apply to the associated devices.

*   The IP address defined in the management domain is the IP address of the Netshot server as seen by the devices of the domain. This can be useful in drivers which use FTP/TFTP to upload configuration items to Netshot.
*   When creating device credential sets, you can assign them to a specific management domain. In that case, only the devices of the domain will use these credential sets.

The device domains are created in the Admin page. A domain can't be deleted if it contains any device or is associated to a specific credential set.

### Device credentials

The credentials used to access devices are globally managed from the Admin page.

You can create SNMP v1, SNMP v2c, SNMP v3, Telnet and SSH (versions 1.5, 1.99 or 2.0) credential sets.

The SSH authentication can either use a simple password, or can be key-based. To add an SSH key credential set, you need the public and the private RSA key couple. Assuming you've generated the keys using `ssh-keygen`, just copy and paste the content of the files, ~/.ssh/id\_rsa (private key) and ~/.ssh/id\_rsa.pub (public key).

Although the credentials are offuscated in the Netshot database, it remains critical to ensure that the access to the Netshot database and to its hosting server is properly secured.

If you associate the credential set to a management domain, it will automatically be used only by the devices of the domain. If you don't specify a management domain, any device will be able to use it.

When adding a device to Netshot, the available credential sets will be tried in turn. The working credential set will be saved as the main one for the device.

### Device types

The Admin page lets the administrator dynamically reload the [Javascript driver files](#devicedrivers).

By clicking on the _Reload the drivers_ button, the driver files will be scanned and reloaded, so any change made to them will be taken into account by Netshot.

Device drivers
--------------

Each supported type of device in Netshot rely on a single Javascript file, which is often called _driver_. This file describes the special attributes of the device type (e.g. running config and configuration register for a Cisco IOS device), and contains runnable code that will be executed when interacting with the device (e.g. taking a snapshot of the device).

### Driver location

The Netshot package (especially the .jar file) contains several built-in drivers for some well known network device operating systems. These drivers are automatically loaded from the package without further action, which makes Netshot able to manage most of the router and switch devices out of the box.

Netshot also automatically loads drivers from the file system, which allows you to add your own driver files, by placing them in the directory defined in the [Netshot configuration file](#netshotconf) by netshot.drivers.path.

If you want to make changes to an existing built-in driver, you can extract it from the .jar file, and copy it to the driver directory. The driver loaded from the file system has priority over the built-in driver.

The drivers can be dynamically reloaded while Netshot runs from the [Admin page](#admin).

### Driver structure

A driver is a Javascript file.

A driver must contain the following global objects:

*   `Info`: object describing the driver.
*   `Device`: object describing the specific attributes of this type of device.
*   `Config`: object describing the attributes of a configuration of a device of this type (an history of these attributes will be kept, as opposed to the device attributes).
*   `CLI`: object containing the logic to interact with the device's CLI, as a state machine.
*   `snapshot(cli, device, config, debug)`: a function to be called each time a snapshot on a device of this type is started.
*   `analyzeSyslog(message)`: function which will be automatically called whenever a Syslog message is received. The function must return true if it recognizes a configuration change notification for the type of device it supports.
*   `analyzeTrap(trap)`: function which will be automatically called whenever a trap message is received (with the right community). The function must return true if it recognizes a configuration change notification for the specific type of device it supports.
*   `snmpAutoDiscover(sysObjectID, sysDesc)`: function which will be called when a device is added to Netshot in autodiscovery mode. The driver will have to look at the sysObjectID and sysDesc and return true if it thinks it can support this device. If it returns true, Netshot will effectively add the device to the database, and assigns this driver to the device for future actions.