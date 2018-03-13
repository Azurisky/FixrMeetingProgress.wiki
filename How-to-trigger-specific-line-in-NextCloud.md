# How to trigger specific line in NextCloud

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


`Select some files and copy or move and then cancel this avtion -> trigger OnDetach`


## For line 535 and 252
Line 535 is included in the method below.
```
private void setChoiceModeAsMultipleModal(Bundle savedInstanceState) {
        Log.d("Tag", "Trigger: ----------setChoiceModeAsMultipleModalOutside---------- By Tom");
        setChoiceMode(ListView.CHOICE_MODE_MULTIPLE_MODAL);
        mMultiChoiceModeListener = new MultiChoiceModeListener();
        if (savedInstanceState != null) {
            mMultiChoiceModeListener.loadStateFrom(savedInstanceState);
            Log.d("Tag", "Trigger: ----------setChoiceModeAsMultipleModal---------- By Tom");
        }
        setMultiChoiceModeListener(mMultiChoiceModeListener);
        ((FileActivity)getActivity()).addDrawerListener(mMultiChoiceModeListener);
    }
```

I added the log into code first as well, but this time I added two logs, one for entering this method, another one for exactly triggering line 535. This method was mainly for setting the choice modal for click and long click. I guess this is kind of initialize method for the main page, so I tried to go to other pages like setting page and then go back to main page. 

`Go to setting page and then go back to main page -> trigger setChoiceModeAsMultipleModal`

For this action, it will only trigger the log outside but not the exactly line 535. Because if we want to trigger line 535, `savedInstanceState != null` should be true. After this, I tried to select  some files and rotate the screen, in this situation, `savedInstanceState != null` will be true and we can reset the main page because we needed to adjust the screen after rotated.

`Select files and then rotate the screen -> trigger line 535`