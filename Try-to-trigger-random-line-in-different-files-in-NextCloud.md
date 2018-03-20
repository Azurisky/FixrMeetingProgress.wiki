# Try to trigger random line in different files in NextCloud

First, there are "authentication", "datamodel", "datastorage", "db", "features", "files", "media", "operations", "providers", "services", "syncadapter", "ui", "utils" and "widgets" folders in this android app. I randomly choose 7 files, 1 line each file and across multiple sub folders, and [here](https://github.com/cuplv/ChimpCheck-Examples/tree/master/real-apps/NextCloud_Real/NextCloud_Android/src/com/owncloud/android) is the link to all the files in this challenge. The files and the line I choose is listed below:
 - authentication/AccountUtils.java          -> line 237
 - datamodel/SyncedFolderProvider.java       -> line 132
 - files/InstantUploadBroadcastReceiver.java -> line 200
 - media/MediaService.java                   -> line 627
 - operarions/RefreshFolderOperation.java    -> line 252
 - syncadapter/FileSyncAdapter.java          -> line 143
 - utils/MimeTypeUtil.java                   -> line 99

## For line 99 in utils/MimeTypeUtil.java
```
    public static int getFolderTypeIconId(boolean isSharedViaUsers, boolean isSharedViaLink) {
        Log.d("Tag", "Trigger: ----------getFolderTypeIconId---------- By Chi");
        if (isSharedViaLink) {
            return R.drawable.folder_public;
        } else if (isSharedViaUsers) {
            return R.drawable.shared_with_me_folder;
        }

        return R.drawable.ic_menu_archive;
    }
```

- First thought: Click on the folder.
- Suddenly trigger when opening a page with folder inside -> Done!

 
