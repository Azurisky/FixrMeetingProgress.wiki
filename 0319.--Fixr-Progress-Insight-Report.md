# Try to trigger random line in different files in NextCloud

First, there are "authentication", "datamodel", "datastorage", "db", "features", "files", "media", "operations", "providers", "services", "syncadapter", "ui", "utils" and "widgets" folders in this android app. I randomly choose 8 files, 1 line each file and across multiple sub folders, and [here](https://github.com/cuplv/ChimpCheck-Examples/tree/master/real-apps/NextCloud_Real/NextCloud_Android/src/com/owncloud/android) is the link to all the files in this challenge. The files and the line I choose is listed below:
 - authentication/AccountUtils.java          -> line 206 :white_check_mark:
 - datamodel/SyncedFolderProvider.java       -> line 132
 - files/InstantUploadBroadcastReceiver.java -> line 200 :white_check_mark:
 - media/MediaService.java                   -> line 627
 - operarions/RefreshFolderOperation.java    -> line 250 :white_check_mark:
 - syncadapter/FileSyncAdapter.java          -> line 143
 - utils/MimeTypeUtil.java                   -> line 99 :white_check_mark:
 - MainApp.java                              -> line 255 :white_check_mark:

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

- First thought: Every time you try to log in should trigger this method -> Correct! I will trigger this method every time I log in.
- After a while, I found that every time I go to main page, I'll trigger this method, not only when I log in. So I guess that every time you enter main page, the app will ask server for new data.
- Key move to trigger this method: Enter the main page.


## For line 200 in files/InstantUploadBroadcastReceiver.java
```
    private void handleNewVideoAction(Context context, Intent intent) {
        ...
        Log_OC.i(TAG, "New video received");
        ...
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
        ...
        );
    }
```
- First thought: Upload a new video -> Meet some problems with upload the video -> skip for a while ->google it and then realize how to upload the video -> Correct!
- Key move to trigger this method: Upload a new video.

## For line 255 in MainApp.java
```
    public static String getUserAgent() {
        String appString = getAppContext().getResources().getString(R.string.user_agent);
        String packageName = getAppContext().getPackageName();
        String version = "";

        PackageInfo pInfo = null;
        try {
            pInfo = getAppContext().getPackageManager().getPackageInfo(packageName, 0);
            if (pInfo != null) {
                version = pInfo.versionName;
            }
        } catch (PackageManager.NameNotFoundException e) {
            Log_OC.e(TAG, "Trying to get packageName", e.getCause());
        }
        Log.d("Tag", "Trigger: ----------getUserAgent---------- By Chi");
        // Mozilla/5.0 (Android) ownCloud-android/1.7.0
        String userAgent = String.format(appString, version);

        return userAgent;
    }
```
- First thought: I should trigger this method when I tried to log in -> Wrong. When will I need to assign a user agent?
- Next: Maybe try to reopen the app -> Wrong. What is a user agent? -> google about the user agent.
- Next: Maybe I need to reinstall the app -> Correct!
- Key move to trigger this method: Reinstall the app.


## For line 206 in authentication/AccountUtils.java 
```
    public static void updateAccountVersion(Context context) {
        Account currentAccount = AccountUtils.getCurrentOwnCloudAccount(context);
        AccountManager accountMgr = AccountManager.get(context);

        if ( currentAccount != null ) {
            String currentAccountVersion = accountMgr.getUserData(currentAccount, Constants.KEY_OC_ACCOUNT_VERSION);
            Log.d("Tag", "Trigger: ----------updateAccountVersion---------- By Chi");
            if (currentAccountVersion == null) {
                Log_OC.i(TAG, "Upgrading accounts to account version #" + ACCOUNT_VERSION);
                Account[] ocAccounts = accountMgr.getAccountsByType(MainApp.getAccountType());
                String serverUrl, username, newAccountName, password;
                Account newAccount;
                ...
                }
            }
        }
    }
```
- First thought: Change some setting in Account -> Wrong. When will we need to check app's version?
- Next: Maybe I should reinstall the app -> Wrong. When should we need the authentication? -> google when situation will we need that.
- Next: Maybe I should try to access app from outside, like share some items into nextcloud -> Correct!
- Key move to trigger this method: Access app from outside.


## For line 627 in media/MediaService.java
```
    public void onAudioFocusChange(int focusChange) {
        if (focusChange > 0) {
            // focus gain; check AudioManager.AUDIOFOCUS_* values
            mAudioFocus = AudioFocus.FOCUS;
            // restart media player with new focus settings
            if (mState == State.PLAYING) {
                configAndStartMediaPlayer();
            }
        Log.d("Tag", "Trigger: ----------onAudioFocusChange---------- By Chi");
        } else if (focusChange < 0) {
            // focus loss; check AudioManager.AUDIOFOCUS_* values
            boolean canDuck = AudioManager.AUDIOFOCUS_LOSS_TRANSIENT_CAN_DUCK == focusChange;
                mAudioFocus = canDuck ? AudioFocus.NO_FOCUS_CAN_DUCK : AudioFocus.NO_FOCUS;
                // start/restart/pause media player with new focus settings
                if (mPlayer != null && mPlayer.isPlaying()) {
                    configAndStartMediaPlayer();
                }
        }
        
    }
```
- First thought: Rotate the screen when playing video -> Wrong. How can I change the focus?
- Next: Try to interrupt the video -> Wrong. What is AudioManager for? -> google.


## For line 132 in datamodel/SyncedFolderProvider.java
```
    public int updateFolderSyncEnabled(long id, Boolean enabled) {
        ...
        int result = 0;
        Cursor cursor = mContentResolver.query(
                ProviderMeta.ProviderTableMeta.CONTENT_URI_SYNCED_FOLDERS,
                null,
                ProviderMeta.ProviderTableMeta._ID + "=?",
                new String[]{String.valueOf(id)},
                null
        );
        Log.d("Tag", "Trigger: ----------updateFolderSyncEnabled---------- By Chi");
        if (cursor != null && cursor.getCount() == 1) {
            while (cursor.moveToNext()) {
                // read sync folder object and update
                SyncedFolder syncedFolder = createSyncedFolderFromCursor(cursor);
                ...
        }
        return result;
    }
```
- First thought: Upload a folder -> Don't know how to upload a folder -> skip for now.


## For line 143 in syncadapter/FileSyncAdapter.java
```
    public synchronized void onPerformSync(Account account, Bundle extras,
            String authority, ContentProviderClient providerClient,
            SyncResult syncResult) {
        Log.d("Tag", "Trigger: ----------onPerformSync---------- By Chi");
        mCancellation = false;
        /* When 'true' the process was requested by the user through the user interface;
       when 'false', it was requested automatically by the system */
        ...
    }
```
- First thought: Cause some async things inside, like rotate or pop out when watch video -> Wrong. 
