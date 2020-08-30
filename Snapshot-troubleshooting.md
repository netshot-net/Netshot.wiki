# Enabling full trace debug

If snapshots keep failing on a specific device, you may want to collect a full trace of the commands and replies exchanged in the background between Netshot and the device. Starting with Netshot 0.8.1, an hidden option makes it easy.

1. Select the device, and click the `Snapshot` button to open the `Take snapshot` dialog.

2. Double-click the icon (the yellow arrow), in order to display the checkbox `Enable full debug of the CLI session (only for troubleshooting)`. Tick the box and click `Save` to start the snapshot.

![](https://user-images.githubusercontent.com/14115661/91665298-d7b36700-eaf4-11ea-91d6-724586654713.png)

3. After the snapshot has failed, just click the `Download debug logs` link to get the full trace.