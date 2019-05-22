**Important note: Downgrades are only supported by restoring a backup of the database.**

1. Get the version from the [Netshot Release Page](https://github.com/netfishers-onl/Netshot/releases), and unzip it on your Netshot server, in a temporary folder:
`$ unzip netshot_x.y.z.zip`

2. Backup your data
Backup the following:
* Your installation folder, e.g. `/usr/local/netshot`
* Your drivers (if your have customized any), e.g. `/usr/local/netshot/drivers`
* Your database (using `mysqldump` for example)
* Your configuration file, e.g. `/etc/netshot.conf`

3. Stop Netshot
`$ sudo service netshot stop`

4. Copy the updated package
`sudo cp netshot.jar /usr/local/netshot`

5. Check release notes for any required additional actions
See the special update notes section in the [Update file](https://github.com/netfishers-onl/Netshot/blob/master/dist/UPDATE.txt).

6. Ensure compatibility of your own drivers
If you have made local changes to your drivers, or have written your own drivers, you should ensure that they are compatible with the new version, and you might want to adapt them.

7. Start Netshot
`$ sudo service netshot start`