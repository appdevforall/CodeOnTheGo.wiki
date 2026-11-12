Because writing files to the shared project folder is slow on Android, CoGo now keeps each project’s build output in the app’s own storage and leaves only your source files in the project folder. In testing on a Pixel 6 Pro, a one-line edit to a large project built in about half the time (2.4 seconds instead of 4.6), and clean builds were about 22% faster. Small projects built 24–35% faster, and on a phone with 1.9 GB of RAM, clean builds took about half the time.

CoGo applies the change the next time you sync a project. If you open a project built before this release, a “Sync to move build output” dialog box offers to sync the project.
![alt](https://appdevforall.org/wp-content/uploads/2026/11/SyncMessage.png)

Because a file manager can’t see app storage, you must use the Export button in the command slider to share or export your APK, AAB, or plugin file. Follow these steps:

1. On the command slider, tap the **Export **button. A pop-up menu is displayed. The menu’s heading displays the kind of file that you’re exporting.
![alt](https://appdevforall.org/wp-content/uploads/2026/11/ExportToolbarStill.png)
![alt](https://appdevforall.org/wp-content/uploads/2026/11/ExportMenu.png)
2. Choose one of the following:
* To extract the item and send it using an app on your device, tap Share. A list of apps that you can use to share the item is displayed. Select an app and follow its steps to share the item.
* To extract the item and place it in the device’s Download folder, tap Copy to Download. The item will be placed in the Download folder.

[Click here to watch a video of these steps](https://youtu.be/_u6kCvgD_QU)