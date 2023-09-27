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

<img src="https://user-images.githubusercontent.com/14115661/105588710-e21b1980-5d91-11eb-8fb3-a478f330bab5.png" alt="Device general information" width="600" />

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

<img width="433" alt="image" src="https://github.com/netfishers-onl/Netshot/assets/14115661/ee6d18b6-c3ba-4794-b6cc-f73e44cee211">

Which items are contained by a configuration is defined by the device driver. Any information that may change over the time, and which changes are important to track should be stored there.

Click on a date to see the content of the configuration. Click on the _Compare_ button to display the differences between two successive configurations, in a new window (ensure your browser is not blocking popups). Items of the configuration defined as _comparable_ in the device driver are automatically compared and differences are displayed. You can navigate through successive changes by using the _Previous_ and _Next_ buttons at the top of the window. You can also compare two non-successive configurations: drag and drop the date of the two configuration entries onto the _Drop to Diff_ targets on the right-hand side of the panel. Then click on the _Compare_ button that should have appeared.

<img src="https://user-images.githubusercontent.com/14115661/105580327-ff4ce980-5d8b-11eb-8f74-3c388977ade9.png" width="600" alt="Differences between two configurations" />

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

<img src="https://user-images.githubusercontent.com/14115661/105580487-edb81180-5d8c-11eb-89e7-2c808ace1749.png" alt="Scheduling a device snapshot" width="400"/>

*   To force a snapshot, click on the _Snapshot_ button in the device view toolbar.
*   As with any other [task](#tasks), you can schedule repeating snapshots.
*   You can also schedule or run snapshots onto groups of devices. To do so, click on the _Schedule task..._ button in the main application toolbar.
*   If the device supports the sending of specific SNMP traps or syslog messages whenever its configuration changes, and assuming the driver supports it too, then Netshot can detect the change and will schedule a snapshot to be automatically taken a few minutes later. The requirements:
    *   The device must be configured to send traps or syslog messages to Netshot.
    *   The [SNMP trap receiver](#snmptrapreceiver) or the [Syslog server](#syslogserver) must be enabled in Netshot.

### Running scripts on devices

You can write and execute custom scripts on a device (or a set of devices), to perform, for example, configuration changes.
To open the run script dialog, click the _Play_ button in the device toolbar.

<img width="672" alt="image" src="https://github.com/netfishers-onl/Netshot/assets/14115661/ff783c67-ad3e-4ec7-acc4-26d97e7bcbb6">

The script must be written in JavaScript. It must contain a function called `run`, which will be the main entry point of the script. It receives two objects as arguments:

* The `cli` object purpose is to execute commands on the device (and collect outputs).
  * `cli.macro("name")` executes a macro defined in the device driver (mainly used to switch to another CLI mode on the device).
  * `cli.command("command")` executes the command on the device.
* The `device` object represents the device, and can be used to retrieve data (as collected by last snapshot).

Since Netshot 0.19, it is possible to define, in the scripts, custom parameters, which will be requested when executing the script.
For example, consider the following script, for IOS devices:

```js
const Input = {
    snmpLocation: {
        label: "Location",
        description: "E.g. FR - Toulouse",
        regExp: /[A-Z]{2} - .+/,
    },
    snmpContact: {
        label: "Contact",
        optional: true,
    },
};

function run(cli, device) {
    // Change SNMP location and contact
    const { snmpLocation, snmpContact } = cli.userInputs;
    cli.macro("configure");
    cli.command(`snmp-server location ${snmpLocation}`);
    if (snmpContact) {
        cli.command(`snmp-server contact ${snmpContact}`);
    }
    else {
        cli.command(`no snmp-server contact`);
    }
    cli.macro("end");
    cli.macro("save");
}
```

When running this script, Netshot will display a form so that the user can fill in values for `snmpLocation` and `snmpContact` parameters. These values will then be accessible in `cli.userInputs` object when the script is actually started.

<img width="672" alt="image" src="https://github.com/netfishers-onl/Netshot/assets/14115661/17e29c12-5bd7-4694-8c3f-d8596c3e8950">



The _Load_ and _Save_ buttons make it easy to store a script and re-execute it later.


 