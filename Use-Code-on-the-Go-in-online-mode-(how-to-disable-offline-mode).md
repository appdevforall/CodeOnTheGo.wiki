To use Code on the Go in online mode, follow these steps:

1. Open preferences. (If you’re on the main page, tap **Preferences**. If you’re in a project, tap the **gear icon** in the sidebar.)
2. Tap **Build and Run**.
3. Tap **Additional Gradle flags**. 
4. Deselect ```--offline```.
5. Tap **OK**. 

To check that Code on the Go is online, build a project that uses dependencies not already cached. If Gradle downloads dependencies or shows “Downloading” messages in the build output panel, online mode is enabled.