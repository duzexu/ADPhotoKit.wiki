# ADPhotoKitConfiguration

Class to modify ADPhotoKit's configuration.

``` swift
public class ADPhotoKitConfiguration 
```

## Properties

### `` `default` ``

Represents a shared configuration used across ADPhotoKit.
Use this instance for modify configuration.

``` swift
public static var `default` 
```

### `locale`

Set framework language, if set nil, framework will use system language. Default is nil.

``` swift
public var locale: Locale? 
```

### `customLocaleValue`

You can custom display text for diffent language on yourself. Default is nil.

``` swift
public var customLocaleValue: [Locale:[ADLocale.LocaleKey: String]]?
```

### `customAlbumOrders`

<dl>
<dt><code>Module_Core</code></dt>
<dd>

Custom album orders, if type not contain, it will not display. Default is ordered by `ADAlbumType.allCases` 's order.

``` swift
public var customAlbumOrders: [ADAlbumType]?
```

</dd>
</dl>

### `customAlert`

<dl>
<dt><code>Module_Core</code></dt>
<dd>

Custom alert. Default to use alert in framework.

``` swift
public var customAlert: ADAlertConfigurable.Type?
```

</dd>
</dl>

### `customCoreUIBundle`

<dl>
<dt><code>Module_UI</code></dt>
<dd>

You can custom `core` image Bundle by this property or simple replace image in `ADPhotoKitCoreUI.bundle`. Default is `ADPhotoKitCoreUI.bundle`.

``` swift
public var customCoreUIBundle: Bundle?
```

</dd>
</dl>

### `statusBarStyle`

<dl>
<dt><code>Module_UI</code></dt>
<dd>

Set status bar style, Default is .lightContent.

``` swift
public var statusBarStyle: UIStatusBarStyle?
```

</dd>
</dl>

### `customProgressHUDBlock`

<dl>
<dt><code>Module_UI</code></dt>
<dd>

Bolck to generate `ProgressHUD`. Default to use hud in framework.

``` swift
public var customProgressHUDBlock: (() -> ADProgressHUDable)?
```

</dd>
</dl>

### `customProgressBlock`

<dl>
<dt><code>Module_UI</code></dt>
<dd>

Bolck to generate `ProgressView`. Default to use view in framework.

``` swift
public var customProgressBlock: (() -> ADProgressableable)?
```

</dd>
</dl>

### `fetchTimeout`

<dl>
<dt><code>Module_UI</code></dt>
<dd>

Timeout for request images from select assets. Defaults is 20.

``` swift
public var fetchTimeout: TimeInterval = 20
```

</dd>
</dl>

### `customAlbumListControllerBlock`

<dl>
<dt><code>Module_UI</code></dt>
<dd>

Block to config `ADAlbumListController`.

``` swift
public var customAlbumListControllerBlock: ((ADAlbumListController) -> Void)?
```

</dd>
</dl>

### `customAlbumListNavBarBlock`

<dl>
<dt><code>Module_UI</code></dt>
<dd>

Bolck to generate `AlbumListNavBar`. Default to use `ADAlbumListNavBarView`.

``` swift
public var customAlbumListNavBarBlock: (() -> ADAlbumListNavBarable)?
```

</dd>
</dl>

### `customAlbumListCellRegistor`

<dl>
<dt><code>Module_UI</code></dt>
<dd>

Bolck to regist cells used in albumlist controller.

``` swift
public var customAlbumListCellRegistor: ((UITableView) -> Void)?
```

</dd>
</dl>

### `customAlbumListCellBlock`

<dl>
<dt><code>Module_UI</code></dt>
<dd>

Bolck to return custom album list cell.

``` swift
public var customAlbumListCellBlock: ((UITableView, IndexPath) -> ADAlbumListCellable)?
```

> 

</dd>
</dl>

### `autoScrollMaxSpeed`

<dl>
<dt><code>Module_UI</code></dt>
<dd>

The max speed (pt/s) of auto scroll. Defaults to 600.

``` swift
public var autoScrollMaxSpeed: CGFloat = 600
```

</dd>
</dl>

### `thumbnailLayout`

<dl>
<dt><code>Module_UI</code></dt>
<dd>

Control thumbnail controller collection appearance.

``` swift
public var thumbnailLayout 
```

</dd>
</dl>

### `customThumbnailControllerBlock`

<dl>
<dt><code>Module_UI</code></dt>
<dd>

Block to config `ADThumbnailViewController`.

``` swift
public var customThumbnailControllerBlock: ((ADThumbnailViewController) -> Void)?
```

</dd>
</dl>

### `customThumbnailNavBarBlock`

<dl>
<dt><code>Module_UI</code></dt>
<dd>

Bolck to generate `ThumbnailNavBar`. Default to use `ADThumbnailNavBarView`.
The parameter `ADPickerStyle` is the style of bar.

``` swift
public var customThumbnailNavBarBlock: ((ADPickerStyle) -> ADThumbnailNavBarable)?
```

</dd>
</dl>

### `customThumbnailToolBarBlock`

<dl>
<dt><code>Module_UI</code></dt>
<dd>

Bolck to generate `ThumbnailToolBar`. Default to use `ADThumbnailToolBarView`.
The parameter `ADPhotoKitConfig` is the config pass through.

``` swift
public var customThumbnailToolBarBlock: ((ADPhotoKitConfig) -> ADThumbnailToolBarable)?
```

</dd>
</dl>

### `customThumbnailCellRegistor`

<dl>
<dt><code>Module_UI</code></dt>
<dd>

Bolck to regist cells used in thumbnail controller.

``` swift
public var customThumbnailCellRegistor: ((UICollectionView) -> Void)?
```

</dd>
</dl>

### `customThumbnailCellBlock`

<dl>
<dt><code>Module_UI</code></dt>
<dd>

Bolck to return custom thumbnail collection cell.

``` swift
public var customThumbnailCellBlock: ((UICollectionView, IndexPath) -> ADThumbnailCellable)?
```

> 

</dd>
</dl>

### `browseItemSpacing`

<dl>
<dt><code>Module_UI</code></dt>
<dd>

Space between browser controller item.

``` swift
public var browseItemSpacing: CGFloat = 40
```

</dd>
</dl>

### `customBrowserControllerBlock`

<dl>
<dt><code>Module_UI</code></dt>
<dd>

Block to config `ADAssetBrowserController`.

``` swift
public var customBrowserControllerBlock: ((ADAssetBrowserController) -> Void)?
```

</dd>
</dl>

### `customBrowserNavBarBlock`

<dl>
<dt><code>Module_UI</code></dt>
<dd>

Bolck to generate `BrowserNavBar`. Default to use `ADBrowserNavBarView`.
The parameter `ADAssetBrowserDataSource` is the datasource of browser controller.

``` swift
public var customBrowserNavBarBlock: ((ADAssetBrowserDataSource) -> ADBrowserNavBarable)?
```

</dd>
</dl>

### `customBrowserToolBarBlock`

<dl>
<dt><code>Module_UI</code></dt>
<dd>

Bolck to generate `BrowserToolBar`. Default to use `ADBrowserToolBarView`.
The parameter `ADAssetBrowserDataSource` is the datasource of browser controller.

``` swift
public var customBrowserToolBarBlock: ((ADAssetBrowserDataSource) -> ADBrowserToolBarable)?
```

</dd>
</dl>

### `customBrowserCellRegistor`

<dl>
<dt><code>Module_UI</code></dt>
<dd>

Bolck to regist cells used in browser controller.

``` swift
public var customBrowserCellRegistor: ((UICollectionView) -> Void)?
```

</dd>
</dl>

### `customBrowserCellBlock`

<dl>
<dt><code>Module_UI</code></dt>
<dd>

Bolck to return custom browser collection cell.
The parameter `ADAsset` is the asset to browser.

``` swift
public var customBrowserCellBlock: ((UICollectionView, IndexPath, ADAsset) -> ADBrowserCellable)?
```

> 

</dd>
</dl>

### `customImageEditBundle`

<dl>
<dt><code>Module_ImageEdit</code></dt>
<dd>

You can custom `image edit` image Bundle by this property or simple replace image in `ADPhotoKitImageEdit.bundle`. Default is `ADPhotoKitImageEdit.bundle`.

``` swift
public var customImageEditBundle: Bundle?
```

</dd>
</dl>

### `systemImageEditTools`

<dl>
<dt><code>Module_ImageEdit</code></dt>
<dd>

System image edit tools. Default is ordered by `ADImageEditTools.all` 's order. You can remove some tools or reorder.

``` swift
public var systemImageEditTools: ADImageEditTools = .all
```

> 

</dd>
</dl>

### `customImageEditToolsBlock`

<dl>
<dt><code>Module_ImageEdit</code></dt>
<dd>

User custom image edit tools. Custom tools is default add after system tools.

``` swift
public var customImageEditToolsBlock: ((UIImage) -> [ADImageEditTool])?
```

#### Parameters

  - image: Original image.

</dd>
</dl>

### `lineDrawColors`

<dl>
<dt><code>Module_ImageEdit</code></dt>
<dd>

System line draw tool selectable colors.

``` swift
public var lineDrawColors: [UIColor] = [.white, .black, UIColor(hex: 0xF14F4F)!, UIColor(hex: 0xF3AA4E)!, UIColor(hex: 0x10C060)!, UIColor(hex: 0x1EB7F3)!, UIColor(hex: 0x8B69EA)!]
```

</dd>
</dl>

### `lineDrawDefaultColorIndex`

<dl>
<dt><code>Module_ImageEdit</code></dt>
<dd>

System line draw tool default color index.

``` swift
public var lineDrawDefaultColorIndex: Int = 2
```

</dd>
</dl>

### `lineDrawWidth`

<dl>
<dt><code>Module_ImageEdit</code></dt>
<dd>

System line draw tool default line width.

``` swift
public var lineDrawWidth: CGFloat = 5
```

</dd>
</dl>

### `mosaicDrawWidth`

<dl>
<dt><code>Module_ImageEdit</code></dt>
<dd>

System mosaic draw tool default line width.

``` swift
public var mosaicDrawWidth: CGFloat = 25
```

</dd>
</dl>

### `imageStickerDataSource`

<dl>
<dt><code>Module_ImageEdit</code></dt>
<dd>

System image picker data source.

``` swift
public var imageStickerDataSource: ADImageStickerDataSource?
```

</dd>
</dl>

### `customImageStickerSelectVC`

<dl>
<dt><code>Module_ImageEdit</code></dt>
<dd>

Custom image sticker select controller.

``` swift
public var customImageStickerSelectVC: ADImageStickerSelectable?
```

</dd>
</dl>

### `customTextStickerEditVCBlock`

<dl>
<dt><code>Module_ImageEdit</code></dt>
<dd>

Custom text sticker edit controller.

``` swift
public var customTextStickerEditVCBlock: ((ADTextSticker?) -> ADTextStickerEditable)?
```

</dd>
</dl>

### `textStickerColors`

<dl>
<dt><code>Module_ImageEdit</code></dt>
<dd>

System text sticker selectable colors.

``` swift
public var textStickerColors: [ADTextStickerColor] = [(.white,.black),(.black,.white),(UIColor(hex: 0xF14F4F)!,.white),(UIColor(hex: 0xF3AA4E)!,.white),(UIColor(hex: 0x10C060)!,.white),(UIColor(hex: 0x1EB7F3)!,.white),(UIColor(hex: 0x8B69EA)!,.white)]
```

</dd>
</dl>

### `textStickerDefaultColorIndex`

<dl>
<dt><code>Module_ImageEdit</code></dt>
<dd>

System text sticker tool default color index.

``` swift
public var textStickerDefaultColorIndex: Int = 0
```

</dd>
</dl>

### `customImageClipVCBlock`

<dl>
<dt><code>Module_ImageEdit</code></dt>
<dd>

Custom image clip controller.

``` swift
public var customImageClipVCBlock: ((ADClipInfo) -> ADImageClipable)?
```

</dd>
</dl>
