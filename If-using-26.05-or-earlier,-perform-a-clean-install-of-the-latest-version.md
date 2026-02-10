If you're using Code on the Go release 26.05 or an earlier version, you may experience a problem where Gradle projects fail to initialize. To resolve this issue, please choose one of the following options: 

* **Uninstall Code on the Go completely, and install the current release**. This is the recommended solution.
* **Install the current release without uninstalling 26.05 or earlier**. We strongly recommend that you uninstall the older version and install the current release. If you choose to keep using an older version, follow the steps below to update your packages.

To update packages for outdated release 26.05 and earlier, follow these steps: 

1. Open **Terminal**.
2. Run `apt update`.
3. Run `apt upgrade -y`.
4. When prompted whether to keep current versions, press **Enter** or type `n`. (If you type `y` instead, your existing settings may be lost.)
5. Run `apt --with-new-pkgs upgrade -y openjdk-21`.
6. Restart Code on the Go.