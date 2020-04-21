# Android Camera

[Camera](https://developer.android.com/training/camera/)

## \<uses-feature\>

- [Camera hardware features](https://developer.android.com/guide/topics/manifest/uses-feature-element#camera-hw-features)
- [PackageManager.FEATURE_CAMERA](https://developer.android.com/reference/android/content/pm/PackageManager.html#FEATURE_CAMERA)

## CameraX API

[CameraX](https://developer.android.com/training/camerax)

- Camera functions provided by [Android Jetpack](https://developer.android.com/jetpack).

## Camera2 API

[android.hardware.camera2](https://developer.android.com/reference/android/hardware/camera2/package-summary)

```
android.hardware.camera2.CameraManager
|  [get]
|  |
|  android.hardware.camera2.CameraCharacteristics
|
[open]
|
android.hardware.camera2.CameraDevice
|  [create]
|  |
|  android.hardware.camera2.CaptureRequest.Builder
|  [add] android.view.Surface (use)            |
|                                              |
[create] android.view.Surface (register)       [build]
|                                              |
android.hardware.camera2.CameraCaptureSession  |
 [request] android.hardware.camera2.CaptureRequest
```

[android.view.Surface](https://developer.android.com/reference/android/view/Surface)

[display]  
[android.view.TextureView](https://developer.android.com/reference/android/view/TextureView)  
[android.view.SurfaceView](https://developer.android.com/reference/android/view/SurfaceView)  
[image]  
[android.media.ImageReader](https://developer.android.com/reference/android/media/ImageReader)  
[video]  
[android.media.MediaRecorder](https://developer.android.com/reference/android/media/MediaRecorder)  

### sample code

- [android-Camera2Basic](https://github.com/googlesamples/android-Camera2Basic)
- [android-Camera2Video](https://github.com/googlesamples/android-Camera2Video/)

## Camera API

**deprecated**

~~[android.hardware.Camera](https://developer.android.com/reference/android/hardware/Camera)~~
