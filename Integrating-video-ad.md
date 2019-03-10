To show video Ad using Lemma SDK use the following steps.

### Initialization 

Lemma SDK needs to have SD cards write permission, for a better user experience the SDK pre-download video ads and play them from local storage. 

```java
 
    protected void onCreate(Bundle savedInstanceState) {

        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);
        mLinerAdContainer = (FrameLayout) findViewById(R.id.ad_container);

        String listPermissionsNeeded[] = {Manifest.permission.WRITE_EXTERNAL_STORAGE, Manifest.permission.ACCESS_COARSE_LOCATION};

        if (ContextCompat.checkSelfPermission(this, listPermissionsNeeded[0]) == PackageManager.PERMISSION_GRANTED && ContextCompat.checkSelfPermission(this, listPermissionsNeeded[1]) == PackageManager.PERMISSION_GRANTED) {

             loadAd();

        } else {
            ActivityCompat.requestPermissions(this, listPermissionsNeeded, REQUEST_ID_MULTIPLE_PERMISSIONS);
        }
   }

    @Override
    public void onRequestPermissionsResult(int requestCode, @NonNull String[] permissions, @NonNull int[] grantResults) {
        super.onRequestPermissionsResult(requestCode, permissions, grantResults);
        loadAd();
    }

    private void loadAd() {

        LemmaSDK.init(this);
        LMAdRequest adRequest = new LMAdRequest(<publisher_id_string>, <ad_unit_id_string>);

        mVAdManager = new LMVideoAdManager(Context, adRequest, new AdManagerCallback() {
            @Override
            public void onAdError(LMVideoAdManager adManager, Error error) {
                // Log Error
            }

            @Override
            public void onAdEvent(AD_EVENT event) {

                AppLog.i(TAG, event.name());
                AppLog.i(TAG, "" + mVAdManager.getCurrentAdLoopStat());

                switch (event) {
                    case AD_LOADED:
                        mVAdManager.startAd();
                        break;
                    default:
                        break;
                }
            }
        });
        mVAdManager.init(mLinerAdContainer);

    }
```

In the above sample code, 
* `Context` : It can be an activity or fragment
* `adRequest` : Valid LMAdRequest object having publisher id and ad unit id.  
* `AdManagerCallback` : Class object which implements `AdManagerCallback` abstract class methods
* `publisher_id_string` : Valid publisher id string shared by Lemma
* `ad_unit_id_string` : Valid ad unit id id string shared by Lemma
* `ViewGroup` : It can be FrameLayout or other layouts as per applications user interface and in which region you want to show the video ad. 

Refer [Sample app](https://github.com/lmsdkdev/lemma-sdk-samples) for these steps.

### `AdManagerCallback` listener methods
**Error call back**
```java
    public void onAdError(LMVideoAdManager adManager, Error error) {
                // Log Error
            }
```
This method is called when Ad manager fails to play or process the ad.

**Ad event call back**
```java
    @Override
    public void onAdEvent(AD_EVENT event) {

        AppLog.i(TAG, event.name());
        AppLog.i(TAG, "" + mVAdManager.getCurrentAdLoopStat());

        switch (event) {
            case AD_LOADED:
                mVAdManager.startAd();
                break;
            default:
                break;
        }
    }

```
This callback is for getting all ad related events, below are supported event

| Event  | Description |
| ------------- | ------------- |
| AD_LOADED  | Ad has Loaded and ready to be played|
| AD_STARTED  | Ad has started playing  |
| AD_PAUSED  | when `mVAdManager.pause()` is called, this event is fired when current playing ad is completed  |
| AD_RESUMED  | when `mVAdManager.resume()` is called, this event is fired immediately  |
| AD_FIRST_QUARTILE  | Ad has completed quartile of its content |
| AD_MID_POINT  | Ad has completed half of its content |
| AD_THIRD_QUARTILE  | Ad has completed 3/4 of its content |
| AD_COMPLETED  | Ad has completed its content |
| AD_LOOP_COMPLETED  | Ad has completed whole ad loop |

### Get statistic of running ad loop
```java
   AppLog.i(TAG, "" + mVAdManager.getCurrentAdLoopStat());
```
API deatils

| Event  | Description |
| ------------- | ------------- |
| mVAdManager.getCurrentAdLoopStat().getCurrentAdIndex()  | Returns index of current ad in ad loop |
| mVAdManager.getCurrentAdLoopStat().getCurrentAdLoopLength()| Returns length of current ad loop |


### Pause/Resume ads
If there is a need of pausing running ad loop, same can be done using `pause` API of `LMVideoAdManager`

*Sample code to pause*
```java
    mVAdManager.pause();
```

If there is a need of resuming, pasued ad loop, same can be done using `resume` API of `LMVideoAdManager`

*Sample code to resume*
```java
    mVAdManager.resume();
```

### Stopping ads
When `mVAdManager.startAd();` called, SDK will start playing ads on ViewGroup region provided by host application. To stop ad playing you can call `<ViewGroup>.removeAllViews();` and call `mVAdManager.destroy();` for cleanup.

*Sample code*
```java
    @Overvride
    public void onAdEvent(AD_EVENT event) {
        if (mVAdManager.getCurrentAdLoopStat().getCurrentAdIndex() == 2 &&
                event == AD_COMPLETED){
            mVAdManager.destroy();
            mVAdManager = null;
        }
    }
```