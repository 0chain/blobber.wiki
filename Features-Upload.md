## Upload


## Stream Upload


## Live Upload

There are two ways to push stream to 0Storage.
- Live mode
- sync mode

### Live mode
 stream is captured directly from your local devices(camera and microphone), and continuous upload to 0Storage. Of course, stream is also pushed to other platforms if you start it on other platforms (eg youtube stream). 

  **NOTE:** 
  >
  > - Ubuntu doesn't support to concurrent push stream to many platforms. It is limited by a device can't be used for multiple-applications
  > - MacOS supports to concurrent push stream to many platforms
  > - Windows is not tested yet

![LiveUpload:Sync](uml/usecase/live_upload_live.png)


### Sync mode
stream is downloaded from remote live feed(eg. youtube url), and continuous upload to 0Storage 

![LiveUpload:Sync](uml/usecase/live_upload_sync.png)