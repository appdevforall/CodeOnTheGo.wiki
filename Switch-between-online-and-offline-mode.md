Starting with release 25.05, Code on the Go now defaults to online mode with the `--offline` flag disabled. To switch between online and offline mode: 

1. Open preferences. (If you’re on the main page, tap **Preferences**. If you’re in a project, tap the **gear icon** in the sidebar.)
2. Tap **Build and Run**.
3. Tap **Additional Gradle flags**. 
4. To operate offline, select `--offline`. To operate online, deselect `--offline`.
5. Tap **OK**. 

To confirm that Code on the Go is online, build a project that uses dependencies not already cached. If Gradle downloads dependencies or shows “Downloading” messages in the build output panel, online mode is enabled.