We are aware that under some conditions, Code on the Go does not create a release build even after you select "Release" in the Build Variants panel. 

To create a release build, use the **Run tasks** option to run the `:app:assembleRelease` Gradle task. The following image shows the **Run tasks** button in the options slider. 

![The Run tasks button](https://drive.google.com/file/d/1_xbs2zZbLpRylgQ2YMl-F184_gTDrCPQ/view)

To run the `:app:assembleRelease` task and create a release build, follow these steps in your project:

1. In the options slider at the top of the page, tap **Run tasks**. 
2. Search for `:app:assembleRelease` in the list of tasks. (You can type a few characters in the search field to narrow the list.)
3. Select the`:app:assembleRelease` task.
4. Tap the green arrow in the upper-right corner. A confirmation page will be displayed.
5. Tap the green arrow to confirm. The task will be executed, and a release build of your app will be created.