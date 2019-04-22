## Configure SDK to play previously downloaded ad loop 
To enalble, this feature create an instance of `LMConfig` and set `playLastSavedLoop` to true and pass it to LMVideoAdManager constructor.
```
 LMConfig config = new LMConfig();
 config.setPlayLastSavedLoop(true);
```
> By default this will be in disabled state.

## Set placeholder video/vast 
When SDK is loaded using init method it downloads all ads before notifying back about its readiness. If you want to play some placeholder video meanwhile you can pass such video/vast using below APIs. Please use one of the below to pass placeholder ad if both set then placeholder vast have higher preference.
### Placeholder vast
```
 LMConfig config = new LMConfig();
           
 String xml = <path_to_xml_file>
 Vast vast = new VastBuilder().build(xml);
 config.setPlaceHolderVast(vast);

 mVAdManager = new LMVideoAdManager(<Context>, <LMAdRequest>,<AdManagerCallback>, config);
 ...

```
where 
* `path_to_xml_file` : local file path to xml e.g. /sdcard/AppName/vast.xml


### Placeholder video
```
 LMConfig config = new LMConfig();
 config.setPlaceHolderVideo(Uri.parse(<local_file_path>),<time_in_seconds>);

 mVAdManager = new LMVideoAdManager(<Context>, <LMAdRequest>,<AdManagerCallback>, config);
 ...

```
where 
* `local_file_path` : local file path to xml e.g. /sdcard/AppName/video.mp4
* `time_in_sconds` : duration for video file `local_file_path` in seconds

