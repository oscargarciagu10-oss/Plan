# Setting up SD Maid SE
Information about different SD Maid SE setup steps.

## Manage Storage
// TODO

## Usage statistics
// TODO

## Storage Access Framework
SD Maid uses the [Android Storage Access framework (SAF)](http://developer.android.com/guide/topics/providers/document-provider.html) to gain access to additional storage areas. SD Maid will ask you to grant access to specific paths that are not accessible by just having the "Manage storage" permission (Just Android Things™️).

* Press the `Grant access` button 
* A new window opens
* If the correct path is already selected, otherwise you have to navigate to the path that SD Maid wants.
* Then press the `Use this folder` button, the setup entry for this path will unlock and be colored green.

Repeat this process until all paths are green.

[[[ https://user-images.githubusercontent.com/1439229/229175730-bc15c389-5336-4935-99d4-f03a24928a66.png | width=100px]]](https://user-images.githubusercontent.com/1439229/229175730-bc15c389-5336-4935-99d4-f03a24928a66.png)
[[[ https://user-images.githubusercontent.com/1439229/229175729-6d8809d6-2903-4771-8d2a-4d4e86715003.png | width=100px]]](https://user-images.githubusercontent.com/1439229/229175729-6d8809d6-2903-4771-8d2a-4d4e86715003.png)
[[[ https://user-images.githubusercontent.com/1439229/229175726-901b8d7e-b133-4409-bb6d-bb68d13ff5c5.png | width=100px]]](https://user-images.githubusercontent.com/1439229/229175726-901b8d7e-b133-4409-bb6d-bb68d13ff5c5.png)
[[[ https://user-images.githubusercontent.com/1439229/229175723-52993fe2-ce5a-469b-86db-b7a713465fa4.png | width=100px]]](https://user-images.githubusercontent.com/1439229/229175723-52993fe2-ce5a-469b-86db-b7a713465fa4.png)

### Troubleshooting
For when things don't go as planned.

#### OPEN_DOCUMENT_TREE ActivityNotFoundException

Granting access to paths via the Storage Access Framework requires an app that lets the user confirm the paths to which access will be granted. This app is the "Documents" app. It's a system app that is built into every Android device since Android 5.0  (`com.android.documentsui` or `com.google.android.documentsui`). If you get this error, then either someone deleted or disabled this app. In most cases someone ran an overzealous "de-bloating" tool that disabled it. You can re-enable it via ADB:

```
adb shell pm enable com.android.documentsui
or
adb shell pm enable com.google.android.documentsui
```

#### Empty window
If the window used to grant access to paths is empty, then your external storage provider package (`com.android.externalstorage`) is maybe disabled (likely through an overzealous "de-bloating tool). You can re-enable it via ADB:

```
adb shell pm enable com.android.externalstorage
```

## Notifications
// TODO

## Accessibility Service
The accessibility service allows SD Maid to interact with your device like a human, i.e. viewing the screen and pressing buttons. SD Maid can use it to automate tedious actions like pressing "Clear cache" on hundreds of apps.

### ACS: Troubleshooting

#### ACS: Enable via ADB

If your device doesn't have a way to enable accessibility services via scree (e.g. a TV device), it's possible to enable the service using ADB by running:

```bash
adb shell settings put secure enabled_accessibility_services eu.darken.sdmse/.automation.core.AutomationService
```

#### ACS: AppOps Restrictions

Android 13+ may apply additional restrictions to apps that have been side-loaded. So if SD Maid is not installed from a known (to Google) source like Google Play or other app stores, then you from may not be able to directly grant some permissions to SD Maid, e.g. start an accessibility service.

To lift these restrictions open SD Maids app settings screen in the system. Open the menu in the top right corner and select `Allow restricted settings`, afterwards you can go back to the list of accessibility services and enable SD Maid's service.

**Note:**
To improve usability (this is sarcasm), Google decided that this setting will only be visible if:

* You at least saw the "Restricted setting" once after clicking SD Maids accessibility service entry
* You have opened the system settings and navigated to SD Maid's settings page by hand, and not through another app or shortcuts.

😮‍💨


Some additional background info [can be found here](https://blog.esper.io/android-13-sideloading-restriction-harder-malware-abuse-accessibility-apis/).

[[[ https://user-images.githubusercontent.com/1439229/229199474-60b829e0-2d03-4e7d-b553-1f704825825f.png | width=100px]]](https://user-images.githubusercontent.com/1439229/229199474-60b829e0-2d03-4e7d-b553-1f704825825f.png)
[[[ https://user-images.githubusercontent.com/1439229/229199476-9f3845cc-4bee-4107-b830-21f39b7d53ec.png | width=100px]]](https://user-images.githubusercontent.com/1439229/229199476-9f3845cc-4bee-4107-b830-21f39b7d53ec.png)
[[[ https://user-images.githubusercontent.com/1439229/229199471-c1db1aa0-d7bf-4185-bdbd-a17e99f18fcf.png | width=100px]]](https://user-images.githubusercontent.com/1439229/229199471-c1db1aa0-d7bf-4185-bdbd-a17e99f18fcf.png)
[[[ https://user-images.githubusercontent.com/1439229/229199469-1b32ad60-4902-457c-a7c3-34faabe9a5bd.png | width=100px]]](https://user-images.githubusercontent.com/1439229/229199469-1b32ad60-4902-457c-a7c3-34faabe9a5bd.png)

## Root access
// TODO