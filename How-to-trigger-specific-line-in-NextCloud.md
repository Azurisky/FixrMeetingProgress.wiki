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