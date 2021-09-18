# ADLocale.LocaleKey

Key for localizable.

``` swift
public enum LocaleKey: String 
```

## Inheritance

`String`

## Enumeration Cases

### `previewCamera`

Camera (拍照)

``` swift
case previewCamera
```

### `previewCameraRecord`

Record (拍摄)

``` swift
case previewCameraRecord
```

### `previewAlbum`

Album (相册)

``` swift
case previewAlbum
```

### `cancel`

Cancel (取消)

``` swift
case cancel
```

### `noPhotoTips`

No Photo (无照片)

``` swift
case noPhotoTips
```

### `loading`

loading, waiting please (加载中，请稍后)

``` swift
case loading
```

### `hudLoading`

waiting... (正在处理...)

``` swift
case hudLoading
```

### `done`

Done (确定)

``` swift
case done
```

### `ok`

OK (确定)

``` swift
case ok
```

### `timeout`

Request timed out (请求超时)

``` swift
case timeout
```

### `noPhotoLibratyAuthority`

Allow %@ to access your album in "Settings"-\>"Privacy"-\>"Photos"
(请在iPhone的"设置-隐私-照片"选项中，允许%@访问你的照片)

``` swift
case noPhotoLibratyAuthority
```

### `noCameraAuthority`

Please allow %@ to access your device's camera in "Settings"-\>"Privacy"-\>"Camera"
(请在iPhone的"设置-隐私-相机"选项中，允许%@访问你的相机)

``` swift
case noCameraAuthority
```

### `noMicrophoneAuthority`

Please allow %@ to access your device's microphone in "Settings"-\>"Privacy"-\>"Microphone"
(请在iPhone的"设置-隐私-麦克风"选项中，允许%@访问你的麦克风)

``` swift
case noMicrophoneAuthority
```

### `cameraUnavailable`

Camera is unavailable (相机不可用)

``` swift
case cameraUnavailable
```

### `photo`

Photos (照片)

``` swift
case photo
```

### `originalPhoto`

Full Image (原图)

``` swift
case originalPhoto
```

### `back`

Back (返回)

``` swift
case back
```

### `edit`

Edit (编辑)

``` swift
case edit
```

### `editFinish`

Done (完成)

``` swift
case editFinish
```

### `revert`

Undo (还原)

``` swift
case revert
```

### `preview`

Preview (预览)

``` swift
case preview
```

### `notAllowMixSelect`

Unable to select video (不能同时选择照片和视频)

``` swift
case notAllowMixSelect
```

### `save`

Save (保存)

``` swift
case save
```

### `saveImageError`

Failed to save the image (图片保存失败)

``` swift
case saveImageError
```

### `saveVideoError`

Failed to save the video (视频保存失败)

``` swift
case saveVideoError
```

### `exceededMaxSelectCount`

Max select count:​ %ld (最多只能选择%ld个)

``` swift
case exceededMaxSelectCount
```

### `imageNotSelectable`

Cannot select image (不能选择图片)

``` swift
case imageNotSelectable
```

### `videoNotSelectable`

Cannot select video (不能选择视频)

``` swift
case videoNotSelectable
```

### `exceededMaxImageSelectCount`

Max count for image selection:​ %ld (最多只能选择%ld张图片)

``` swift
case exceededMaxImageSelectCount
```

### `exceededMaxVideoSelectCount`

Max count for video selection:​ %ld (最多只能选择%ld个视频)

``` swift
case exceededMaxVideoSelectCount
```

### `lessThanMinVideoSelectCount`

Min count for video selection:​ %ld (最少选择%ld个视频)

``` swift
case lessThanMinVideoSelectCount
```

### `longerThanMaxVideoDuration`

Unable to select video with a duration longer than %lds
(不能选择超过%ld秒的视频)

``` swift
case longerThanMaxVideoDuration
```

### `shorterThanMaxVideoDuration`

Unable to select video with a duration shorter than %lds
(不能选择低于%ld秒的视频)

``` swift
case shorterThanMaxVideoDuration
```

### `iCloudVideoLoadFaild`

Unable to sync from iCloud (iCloud无法同步)

``` swift
case iCloudVideoLoadFaild
```

### `imageLoadFailed`

loading failed (图片加载失败)

``` swift
case imageLoadFailed
```

### `customCameraTips`

Tap to take photo and hold to record video (轻触拍照，按住摄像)

``` swift
case customCameraTips
```

### `customCameraTakePhotoTips`

Tap to take photo (轻触拍照)

``` swift
case customCameraTakePhotoTips
```

### `customCameraRecordVideoTips`

hold to record video (按住摄像)

``` swift
case customCameraRecordVideoTips
```

### `minRecordTimeTips`

Record at least %lds (至少录制%ld秒)

``` swift
case minRecordTimeTips
```

### `cameraRoll`

Recents (所有照片)

``` swift
case cameraRoll
```

### `panoramas`

Panoramas (全景照片)

``` swift
case panoramas
```

### `videos`

Videos (视频)

``` swift
case videos
```

### `favorites`

Favorites (个人收藏)

``` swift
case favorites
```

### `timelapses`

Time-Lapse (延时摄影)

``` swift
case timelapses
```

### `recentlyAdded`

Recently Added (最近添加)

``` swift
case recentlyAdded
```

### `bursts`

Bursts (连拍快照)

``` swift
case bursts
```

### `slomoVideos`

Slo-mo (慢动作)

``` swift
case slomoVideos
```

### `selfPortraits`

Selfies (自拍)

``` swift
case selfPortraits
```

### `screenshots`

Screenshots (屏幕快照)

``` swift
case screenshots
```

### `depthEffect`

Portrait (人像)

``` swift
case depthEffect
```

### `livePhotos`

Live Photo

``` swift
case livePhotos
```

### `animated`

Animated (动图)

``` swift
case animated
```

### `myPhotoStream`

My Photo Stream (我的照片流)

``` swift
case myPhotoStream
```

### `noTitleAlbumListPlaceholder`

All Photos (所有照片)

``` swift
case noTitleAlbumListPlaceholder
```

### `unableToAccessAllPhotos`

Unable to access all photos, go to settings (无法访问所有照片，前往设置)

``` swift
case unableToAccessAllPhotos
```

### `textStickerReleaseToDelete`

Release to delete (松手即可删除)

``` swift
case textStickerReleaseToDelete
```

### `textStickerDeleteTips`

Drag here to remove (拖到此处删除)

``` swift
case textStickerDeleteTips
```

## Properties

### `localeTextValue`

Return key's localizable text.

``` swift
public var localeTextValue: String 
```
