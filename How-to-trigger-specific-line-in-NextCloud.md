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