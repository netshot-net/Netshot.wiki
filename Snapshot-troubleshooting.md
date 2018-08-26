# Enabling full trace debug

If snapshots keep failing on a specific device, you may want to collect a full trace of the commands and replies exchanged in the background between Netshot and the device. Starting with Netshot 0.8.1, an hidden option makes it easy.

1. Select the device, and click the `Snapshot` button to open the `Take snapshot` dialog.

2. Double-click the icon (the yellow arrow), in order to display the checkbox `Enable full debug of the CLI session (only for troubleshooting)`. Tick the box and click `Save` to start the snapshot.

![](https://user-images.githubusercontent.com/14115661/43369836-13f507de-9375-11e8-858c-78a7b38f7dbc.png)

3. After the snapshot has failed, just click the `Download debug logs` link to get the full trace.