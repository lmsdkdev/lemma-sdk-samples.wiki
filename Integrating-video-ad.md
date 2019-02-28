To show video ad using Lemma SDK use following steps.

## Initialization 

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
        mVAdManager = new VAdManager(MainActivity.this,
                MainActivity.this,
                <LEMMA_AD_UNIT_URL>);
        mVAdManager.init(mLinerAdContainer);

    }
```

