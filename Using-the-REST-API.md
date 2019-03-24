# Introduction

Netshot exposes most of its features to third-party or own-made scripts via a REST API.

The Web User Interface totally relies on the REST API to communicate with the server. This means that any feature available in the Web interface has a corresponding endpoint within the REST API.

The REST API supports both XML and JSON encoding.

# Example

Here is a very quick example on how to start a scanning task. Let's use cURL to pass the REST commands, from the Linux command line -- in real life the same REST commands would probably be initiated from a Python or Perl script. We're going to ask Netshot to scan the subnet 10.16.16.0/24 in order to discover network devices. That's the programmatic equivalent to the _Scan subnet(s) for devices_ option in the _Add device..._ menu within the Netshot web UI.

Let's assume the Netshot server is available on https://netshotserver:8443/, and the read-write account to use is _script_ with a password of _automation_.

**Authentication**:

`$ curl -k -v -X POST -H "Content-Type: application/json" -H "Accept: application/json" -d '{ "username": "script", "password": "automation" }' https://netshotserver:8443/api/user`

Note down the authentication cookie: `JSESSIONID=[the ID]`.

**Schedule the scan task**, to run immediately:

`$ curl -k -v -X POST -H "Content-Type: application/json" -H "Accept: application/json" -H "Cookie: JSESSIONID=[the ID from step 1]" -d '{ "type": "ScanSubnetsTask", "domain": "1", "subnets": "10.16.16.0/24" }' https://netshotserver:8443/api/tasks`

(Optional) **Close the session**:

`$ curl -k -v -X DELETE -H "Accept: application/json" -H "Cookie: JSESSIONID=[the ID from step 1]" https://netshotserver:8443/api/user/0`

Netshot should start scanning the devices in the provided subnet, using the SNMP credentials it knows about. Any new device will be added to the DB and further discovered (configuration snapshot, compliance check, etc.).

# Endpoints

The list of endpoints can be retrieved from a running Netshot server via [https://[server:port]/api/application.wadl](https://[server:port]/api/application.wadl).

# Using DevTools to track the calls

While browsing the Netshot Web UI, open the Developper Tools (F12) of Chrome or Firefox, and switch to the _Network_ tab to display the list of REST calls.
