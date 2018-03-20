# Try to trigger random line in different files in NextCloud

First, there are "authentication", "datamodel", "datastorage", "db", "features", "files", "media", "operations", "providers", "services", "syncadapter", "ui", "utils" and "widgets" folders in this android app. I randomly choose 7 files, 1 line each file and across multiple sub folders, and [here](https://github.com/cuplv/ChimpCheck-Examples/tree/master/real-apps/NextCloud_Real/NextCloud_Android/src/com/owncloud/android) is the link to all the files in this challenge. The files and the line I choose is listed below:
 - authentication/AccountUtils.java          -> line 237
 - datamodel/SyncedFolderProvider.java       -> line 132
 - files/InstantUploadBroadcastReceiver.java -> line 200
 - media/MediaService.java                   -> line 627
 - operarions/RefreshFolderOperation.java    -> line 250
 - syncadapter/FileSyncAdapter.java          -> line 143
 - utils/MimeTypeUtil.java                   -> line 99
 - MainApp.java                              -> line 255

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
- Suddenly trigger when opening a page with folder inside. -> Done!
- Key move to trigger this method: Open a page with folder.


## For line 250 in operarions/RefreshFolderOperation.java
```
    private void updateUserProfile() {
        GetUserProfileOperation update = new GetUserProfileOperation();
        RemoteOperationResult result = update.execute(mStorageManager, mContext);
        if (!result.isSuccess()) {
            Log_OC.w(TAG, "Couldn't update user profile from server");
        } else {
            Log.d("Tag", "Trigger: ----------updateUserProfile---------- By Chi");
            Log_OC.i(TAG, "Got display name: " + result.getData().get(0));
        }
    }
```

- First thought: Every time you try to log in should trigger this method. -> Correct! I will trigger this method every time I log in.
- After a while, I found that every time I go to main page, I'll trigger this method, not only when I log in. So I guess that every time you enter main page, the app will ask server for new data.
- Key move to trigger this method: Enter the main page.


## For line 200 in files/InstantUploadBroadcastReceiver.java
```
    private void handleNewVideoAction(Context context, Intent intent) {
        Cursor c = null;
        String file_path = null;
        String file_name = null;
        String mime_type = null;
        long date_taken = 0;

        Log_OC.i(TAG, "New video received");

        if (!PreferenceManager.instantVideoUploadEnabled(context)) {
            Log_OC.d(TAG, "Instant video upload disabled, ignoring new video");
            return;
        }

        Account account = AccountUtils.getCurrentOwnCloudAccount(context);
        if (account == null) {
            Log_OC.w(TAG, "No account found for instant upload, aborting");
            return;
        }

        String[] CONTENT_PROJECTION = {Video.Media.DATA, Video.Media.DISPLAY_NAME, Video.Media.MIME_TYPE,
                Video.Media.SIZE};
        c = context.getContentResolver().query(intent.getData(), CONTENT_PROJECTION, null, null, null);
        if (!c.moveToFirst()) {
            Log_OC.e(TAG, "Couldn't resolve given uri: " + intent.getDataString());
            return;
        }
        Log.d("Tag", "Trigger: ----------handleNewVideoAction---------- By Chi");
        file_path = c.getString(c.getColumnIndex(Video.Media.DATA));
        file_name = c.getString(c.getColumnIndex(Video.Media.DISPLAY_NAME));
        mime_type = c.getString(c.getColumnIndex(Video.Media.MIME_TYPE));
        c.close();
        date_taken = System.currentTimeMillis();
        Log_OC.d(TAG, file_path + "");

        int behaviour = getUploadBehaviour(context);
        FileUploader.UploadRequester requester = new FileUploader.UploadRequester();
        requester.uploadNewFile(
                context,
                account,
                file_path,
                FileStorageUtils.getInstantVideoUploadFilePath(context, file_name, date_taken),
                behaviour,
                mime_type,
                true,           // create parent folder if not existent
                UploadFileOperation.CREATED_AS_INSTANT_VIDEO
        );
    }
```
