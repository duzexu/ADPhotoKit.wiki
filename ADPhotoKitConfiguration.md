# ADPhotoKitConfiguration

``` swift
public class ADPhotoKitConfiguration 
```

## Properties

### `` `default` ``

``` swift
public static var `default` 
```

### `locale`

Set framework language, if set nil, framework will use system language. Default is nil.

``` swift
public var locale: Locale? 
```

### `customLocaleValue`

You can custom display text for diffent language on yourself.

``` swift
public var customLocaleValue: [Locale:[ADLocale.LocaleKey: String]]?
```

### `customAlbumOrders`

Custom album orders, if type not contain, it will not display. Default is ordered by `ADAlbumType.allCases` 's order.

``` swift
public var customAlbumOrders: [ADAlbumType]?
```

### `customUIBundle`

<dl>
<dt><code>Module_UI</code></dt>
<dd>

You can custom image Bundle by this property or simple replace image in `ADPhotoKitUI.bundle`

``` swift
public var customUIBundle: Bundle?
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

hud

``` swift
public var customProgressHUDBlock: (() -> ADProgressHUDable)?
```

</dd>
</dl>

### `customProgressBlock`

<dl>
<dt><code>Module_UI</code></dt>
<dd>

progress

``` swift
public var customProgressBlock: (() -> ADProgressableable)?
```

</dd>
</dl>

### `fetchTimeout`

<dl>
<dt><code>Module_UI</code></dt>
<dd>

fetch image timeout

``` swift
public var fetchTimeout: TimeInterval = 20
```

</dd>
</dl>

### `customAlbumListControllerBlock`

<dl>
<dt><code>Module_UI</code></dt>
<dd>

album

``` swift
public var customAlbumListControllerBlock: ((ADAlbumListController) -> Void)?
```

</dd>
</dl>

### `customAlbumListNavBarBlock`

<dl>
<dt><code>Module_UI</code></dt>
<dd>

``` swift
public var customAlbumListNavBarBlock: (() -> ADAlbumListNavBarable)?
```

</dd>
</dl>

### `customAlbumListCellRegistor`

<dl>
<dt><code>Module_UI</code></dt>
<dd>

``` swift
public var customAlbumListCellRegistor: ((UITableView) -> Void)?
```

</dd>
</dl>

### `customAlbumListCellBlock`

<dl>
<dt><code>Module_UI</code></dt>
<dd>

``` swift
public var customAlbumListCellBlock: ((UITableView, IndexPath) -> ADAlbumListCellable)?
```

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

thumbnail layout

``` swift
public var thumbnailLayout 
```

</dd>
</dl>

### `customThumbnailControllerBlock`

<dl>
<dt><code>Module_UI</code></dt>
<dd>

``` swift
public var customThumbnailControllerBlock: ((ADThumbnailViewController) -> Void)?
```

</dd>
</dl>

### `customThumbnailNavBarBlock`

<dl>
<dt><code>Module_UI</code></dt>
<dd>

``` swift
public var customThumbnailNavBarBlock: ((ADPickerStyle) -> ADThumbnailNavBarable)?
```

</dd>
</dl>

### `customThumbnailToolBarBlock`

<dl>
<dt><code>Module_UI</code></dt>
<dd>

``` swift
public var customThumbnailToolBarBlock: ((ADPhotoKitConfig) -> ADThumbnailToolBarable)?
```

</dd>
</dl>

### `customThumbnailCellRegistor`

<dl>
<dt><code>Module_UI</code></dt>
<dd>

``` swift
public var customThumbnailCellRegistor: ((UICollectionView) -> Void)?
```

</dd>
</dl>

### `customThumbnailCellBlock`

<dl>
<dt><code>Module_UI</code></dt>
<dd>

``` swift
public var customThumbnailCellBlock: ((UICollectionView, IndexPath) -> ADThumbnailCellable)?
```

</dd>
</dl>

### `browseItemSpacing`

<dl>
<dt><code>Module_UI</code></dt>
<dd>

browser layout

``` swift
public var browseItemSpacing: CGFloat = 40
```

</dd>
</dl>

### `customBrowserControllerBlock`

<dl>
<dt><code>Module_UI</code></dt>
<dd>

``` swift
public var customBrowserControllerBlock: ((ADAssetBrowserController) -> Void)?
```

</dd>
</dl>

### `customBrowserNavBarBlock`

<dl>
<dt><code>Module_UI</code></dt>
<dd>

``` swift
public var customBrowserNavBarBlock: ((ADAssetBrowserDataSource) -> ADBrowserNavBarable)?
```

</dd>
</dl>

### `customBrowserToolBarBlock`

<dl>
<dt><code>Module_UI</code></dt>
<dd>

``` swift
public var customBrowserToolBarBlock: ((ADAssetBrowserDataSource) -> ADBrowserToolBarable)?
```

</dd>
</dl>

### `customBrowserCellRegistor`

<dl>
<dt><code>Module_UI</code></dt>
<dd>

``` swift
public var customBrowserCellRegistor: ((UICollectionView) -> Void)?
```

</dd>
</dl>

### `customBrowserCellBlock`

<dl>
<dt><code>Module_UI</code></dt>
<dd>

``` swift
public var customBrowserCellBlock: ((UICollectionView, IndexPath, ADAsset) -> ADBrowserCellable)?
```

</dd>
</dl>
