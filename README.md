# NetFilter
NetFilter is a powerful and feature-rich firewall application for Android. It is designed to give users granular control over which applications are permitted to access the internet. Essentially, it acts as a user-friendly front-end for the robust iptables firewall built into the Linux kernel, which is the foundation of the Android operating system.

This application is ideal for users focused on enhancing privacy, improving security, saving mobile data, and extending battery life by managing network traffic.

Critical Prerequisites: Root Access and Iptables Support

Before using NetFilter, it is crucial to understand its core requirements. As clearly indicated by the initial error messages, the app will not function without the following:

Root Access: The app requires superuser (root) permissions to manage the device's network rules. The error message "Could not acquire root access. Your device must be rooted to use NetFilter" confirms that a standard, non-rooted device cannot run this application.

Iptables Support: The device's operating system (ROM) must have the necessary iptables modules. The second error, "Could not find support for iptables targets and chains," means that even on a rooted device, the firewall cannot work if the underlying system framework is missing.

Main Interface and Core Functionality

The main screen of NetFilter lists all the applications and system services installed on your device, such as "(adb) - Android Debug Bridge," "(kernel) - Linux kernel," and user apps like "3D Model Viewer."

Next to each entry are checkboxes that allow you to define rules for different network types. The primary function is to:

Allow: Grant an app permission to access the internet.

Deny: Block an app from accessing the internet.

Key Features and Capabilities

The screenshots reveal a comprehensive set of features for advanced users:

Multi-Network Control: Users can create separate rules for various network conditions, including:

Wi-Fi

Mobile Data (2G, 3G, LTE/4G)

LAN (Local Area Network)

Roaming

VPN

Tethering (Bluetooth/USB)

Tor

Advanced Rule Management:

Sorting: The app list can be sorted by different criteria, such as "By name (default)," "By install/update," or "By UID," for easier navigation.

Batch Actions: You can apply actions to all apps simultaneously, such as "Invert all," "Clone," or "Clear All" rules.

Import/Export: Save your firewall configuration by exporting rules and preferences. You can later import them, which is useful when setting up a new device.

Customization and Advanced Settings:

Custom Scripts: For expert users, NetFilter offers the ability to execute custom iptables commands when the firewall starts up or shuts down. This allows for highly personalized and complex rule sets.

Preferences: The extensive preferences menu includes options to modify UI Preferences, change Themes, manage Logs, adjust Security settings, and configure other operational aspects of the app.

Logging: The "View log" feature enables you to monitor which applications are trying to access the network and whether they were allowed or blocked by the firewall.

Primary Benefits:

Network Control: The core feature to restrict which apps can access data networks.

Data Savings: Perfect for limited data plans, as it prevents apps from consuming data in the background.

Privacy Protection: Enhances privacy by controlling unwanted data transmission from apps to the internet.


