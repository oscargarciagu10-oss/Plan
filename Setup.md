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

## Accessibility service
// TODO

## Root access
// TODO