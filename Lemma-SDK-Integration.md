This guide shows you how to integrate Lemma video ads into an Android app.

## Initialization 

Lemma SDK needs to have SD cards write permission, for better user experience the SDK pre-download video ads and play them from local storage. 

```java
 
String listPermissionsNeeded[] = {Manifest.permission.WRITE_EXTERNAL_STORAGE, Manifest.permission.ACCESS_COARSE_LOCATION};

if (ContextCompat.checkSelfPermission(this, listPermissionsNeeded[0]) == PackageManager.PERMISSION_GRANTED
               && ContextCompat.checkSelfPermission(this, listPermissionsNeeded[1]) == PackageManager.PERMISSION_GRANTED) {

            LemmaSDK.init(<Context>);

        } else {
            ActivityCompat.requestPermissions(this, listPermissionsNeeded, REQUEST_ID_MULTIPLE_PERMISSIONS);
        }
```

### [Proceed to Ad integration started](./Get-started)