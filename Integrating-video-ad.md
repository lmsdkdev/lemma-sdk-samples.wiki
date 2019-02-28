To show video Ad using Lemma SDK use following steps.

### Initialization 

Lemma SDK needs to have SD cards write permission, for a better user experience the SDK pre-download video ads and play them from local storage. 

```java
 
String listPermissionsNeeded[] = {Manifest.permission.WRITE_EXTERNAL_STORAGE, Manifest.permission.ACCESS_COARSE_LOCATION};

if (ContextCompat.checkSelfPermission(this, listPermissionsNeeded[0]) == PackageManager.PERMISSION_GRANTED
               && ContextCompat.checkSelfPermission(this, listPermissionsNeeded[1]) == PackageManager.PERMISSION_GRANTED) {

            loadAd();

        } else {
            ActivityCompat.requestPermissions(this, listPermissionsNeeded, REQUEST_ID_MULTIPLE_PERMISSIONS);
        }

@Override
    public void onRequestPermissionsResult(int requestCode, @NonNull String[] permissions, @NonNull int[] grantResults) {
        super.onRequestPermissionsResult(requestCode, permissions, grantResults);
        loadAd();
    }

private void loadAd() {

        // Initialize SDK
        LemmaSDK.init(MainActivity.this);

        // Initialize Video ad manager
        mVAdManager = new VAdManager(<Context>,
                <AdManagerCallback>,
                <LEMMA_AD_UNIT_URL>);
        mVAdManager.init(<ViewGroup>);

    }
```

In the above sample code, 
* `Context` : It can be an activity or fragment
* `AdManagerCallback` : Class object which implements `AdManagerCallback` interface
* `LEMMA_AD_UNIT_URL` : Valid Ad unit URL as string share by Lemma
* `ViewGroup` : It can be FrameLayout or other layouts as per applications user interface and in which regision you want to show the video ad. 

### Implement listener methods & start ad loading
```
    /**
     * This method is called when SDK gets error while fetching/playing video ads
     */
    public abstract void onAdError(VAdManager adManager, final int errorType){
      // Get error types
    }

 
    /**
     * @method onAdEvent()
     * @discussion This method is called for each event from AdEventType
     */
    public abstract void onAdEvent(final AD_EVENT event){
      // event will be one of the value AdManagerCallback.AD_EVENT

       // Check event for AD_LOADED & start plaing ad by calling startAd();
       switch (event) {
            case AD_LOADED:
                mVAdManager.startAd();
                break;
            default:
                break;
        }
    }

    /**
     * @method onAdEvent()
     * @discussion This method is called to cofirm about firing impression trackers
     */
    public abstract boolean shouldFireImpressions(){
     return true;
    }
```
Refer [Sample app](https://github.com/lmsdkdev/lemma-sdk-samples) for these steps.

### Stopping ads
When `mVAdManager.startAd();` called SDK will start playing ads on ViewGroup region provided by host application. To stop ad playing you can call `<ViewGroup>.removeAllViews();` and call `mVAdManager.destroyAd();` for cleanup.

*Sample code*
```
<ViewGroup>.removeAllViews();

mVAdManager.destroyAd();
```