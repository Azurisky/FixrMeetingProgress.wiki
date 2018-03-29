# How to trigger specific line in NextCloud - 3/12


## For line 168
Line 168 is included in the method below.
```
    public void onDetach() {
        setOnRefreshListener(null);
        Log.d("Tag", "Trigger: ----------onDetach---------- By Evan");
        mContainerActivity = null;
        super.onDetach();
    }
```
First, I added a log message to know if this line was triggered. Then I looked into the code, realized that this function was mainly for free the app, mostly was triggered when the page was destroyed or the file was detached. So I tried some action would cause similar things, like select some items first, trying to move them and cancel this whole action, this line will be trigger in this situation.


`Select some files and copy or move and then cancel this action -> trigger OnDetach`


## For line 535 and 252
Line 535 is included in the method below.
```
    private void setChoiceModeAsMultipleModal(Bundle savedInstanceState) {
        Log.d("Tag", "Trigger: ----------setChoiceModeAsMultipleModalOutside---------- By Tom");
        setChoiceMode(ListView.CHOICE_MODE_MULTIPLE_MODAL);
        mMultiChoiceModeListener = new MultiChoiceModeListener();
        if (savedInstanceState != null) {
            mMultiChoiceModeListener.loadStateFrom(savedInstanceState);
            Log.d("Tag", "Trigger: ----------setChoiceModeAsMultipleModal---------- By Tom");    //Line 535
        }
        setMultiChoiceModeListener(mMultiChoiceModeListener);
        ((FileActivity)getActivity()).addDrawerListener(mMultiChoiceModeListener);
    }
```

I added the log into code first as well, but this time I added two logs, one for entering this method, another one for exactly triggering line 535. This method was mainly for setting the choice modal for click and long click. I guess this is kind of initialize method for the main page, so I tried to go to other pages like setting page and then go back to main page. 

`Go to setting page and then go back to main page -> trigger setChoiceModeAsMultipleModal`

For this action, it will only trigger the log outside but not the exactly line 535. Because if we want to trigger line 535, `savedInstanceState != null` should be true. After this, I tried to select  some files and rotate the screen, in this situation, `savedInstanceState != null` will be true and we can reset the main page because we needed to adjust the screen after rotated.

`Select files and then rotate the screen -> trigger line 535`

But why I also mentioned line 252 in this block? That's because when I tried to trigger line 535, I triggered line 252 as well. In my understand, line 252 was for initializing too, so when I triggered line 535, I tried to do some actions would reset the page, and then line 252 which is part of initializing was triggered too.

Line 252 is included in the method below.
```
    private void registerFabUploadListeners() {
        Log.d("Tag", "Trigger: ----------registerFabUploadListeners---------- By Chance");    //Line 252
        getFabUpload().setOnClickListener(new View.OnClickListener() {
            @Override
            public void onClick(View v) {
                UploadFilesActivity.startUploadActivityForResult(getActivity(), ((FileActivity) getActivity())
                        .getAccount(), FileDisplayActivity.REQUEST_CODE__SELECT_FILES_FROM_FILE_SYSTEM);
                getFabMain().collapse();
                recordMiniFabClick();
                Log.d("Tag", "Trigger: ----------onClickInRegisterFabUploadListeners---------- By Chi");
            }
        });

        getFabUpload().setOnLongClickListener(new View.OnLongClickListener() {
            @Override
            public boolean onLongClick(View v) {
                Toast.makeText(getActivity(), R.string.actionbar_upload, Toast.LENGTH_SHORT).show();
                return true;
            }
        });
    }
```

This method is about registering the listener for click and long click, so it is part of initialization. So both of the action below will trigger this line.
```
Go to setting page and then go back to main page -> trigger registerFabUploadListeners
Select files and then rotate the screen -> trigger registerFabUploadListeners
```


## For line 574
Line 574 is included in the method below.

```
    public int onBrowseUp() {
        OCFile parentDir;
        int moveCount = 0;
        Log.d("Tag", "Trigger: ----------onBrowseUpOutside---------- By Tom");
        if (mFile != null) {
            FileDataStorageManager storageManager = mContainerActivity.getStorageManager();

            String parentPath = null;
            if (mFile.getParentId() != FileDataStorageManager.ROOT_PARENT_ID) {
                Log.d("Tag", "Trigger: ----------onBrowseUp---------- By Tom");    //Line 574
                parentPath = new File(mFile.getRemotePath()).getParent();
                parentPath = parentPath.endsWith(OCFile.PATH_SEPARATOR) ? parentPath :
                        parentPath + OCFile.PATH_SEPARATOR;
                parentDir = storageManager.getFileByPath(parentPath);
                moveCount++;
            } else {
                parentDir = storageManager.getFileByPath(OCFile.ROOT_PATH);
            }
            while (parentDir == null) {
                parentPath = new File(parentPath).getParent();
                parentPath = parentPath.endsWith(OCFile.PATH_SEPARATOR) ? parentPath :
                        parentPath + OCFile.PATH_SEPARATOR;
                parentDir = storageManager.getFileByPath(parentPath);
                moveCount++;
            }   // exit is granted because storageManager.getFileByPath("/") never returns null
            mFile = parentDir;

            listDirectory(mFile, MainApp.isOnlyOnDevice());

            onRefresh(false);

            // restore index and top position
            restoreIndexAndTopPosition();

        }   // else - should never happen now

        return moveCount;
    }
```

Actually, I think this method will be included in initialization part as well, but this method didn't get triggered when initializing. Instead, when I went into deeper folder and then went back , this method would be triggered, I'm not pretty sure why was this happened, but I still kind of solved this.

`Click folder and then go back to main page -> trigger OnBrowseUp`


## For line 523
Line 523 is included in the method below.

```
    public void loadStateFrom(Bundle savedInstanceState) {
        Log.d("Tag", "Trigger: ----------loadStateFromOutside---------- By Tom");
        mActionModeClosedByDrawer = savedInstanceState.getBoolean(
            KEY_ACTION_MODE_CLOSED_BY_DRAWER,
            mActionModeClosedByDrawer
        );
        SparseBooleanArrayParcelable sbap = savedInstanceState.getParcelable(
            KEY_SELECTION_WHEN_CLOSED_BY_DRAWER
        );
        if (sbap != null) {
            mSelectionWhenActionModeClosedByDrawer = sbap.getSparseBooleanArray();
            Log.d("Tag", "Trigger: ----------loadStateFrom---------- By Tom");    //Line 523
        }
    }
```

Actually, this method will be triggered when we do `Select files and then rotate the screen`. But it will only trigger the outside log, but not the inside log which was exactly line 523. The reason should be `sbap == null` will be true when I rotated the screen and the page was reset. However, I couldn't find a way to keep sbap when resetting, I didn't know a lot about "Sparse Boolean Array Parcelable" as well, which was the key to trigger this line. So I'm still trying this now.