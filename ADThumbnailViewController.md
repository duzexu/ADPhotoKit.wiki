# ADThumbnailViewController

Controller to display assets in album.

``` swift
public class ADThumbnailViewController: UIViewController 
```

## Inheritance

[`ADAssetBrowserTransitionContextTo`](./ADAssetBrowserTransitionContextTo), `UICollectionViewDataSource`, `UICollectionViewDelegateFlowLayout`, `UIImagePickerControllerDelegate`, `UINavigationControllerDelegate`, `UIViewController`

## Properties

### `collectionView`

View to display asset.

``` swift
public var collectionView: UICollectionView!
```

### `dataSource`

The data source of album assets.

``` swift
public var dataSource: ADAssetListDataSource!
```

### `selectAlbumBlock`

Return back to `albumListController` when ADPickerStyle is `normal`

``` swift
public var selectAlbumBlock: (([ADSelectAssetModel]) -> Void)?
```

### `preferredStatusBarStyle`

``` swift
public override var preferredStatusBarStyle: UIStatusBarStyle 
```

## Methods

### `viewDidLoad()`

``` swift
public override func viewDidLoad() 
```

### `viewWillAppear(_:)`

``` swift
public override func viewWillAppear(_ animated: Bool) 
```

### `viewWillDisappear(_:)`

``` swift
public override func viewWillDisappear(_ animated: Bool) 
```

### `collectionView(_:layout:minimumInteritemSpacingForSectionAt:)`

``` swift
public func collectionView(_ collectionView: UICollectionView, layout collectionViewLayout: UICollectionViewLayout, minimumInteritemSpacingForSectionAt section: Int) -> CGFloat 
```

### `collectionView(_:layout:minimumLineSpacingForSectionAt:)`

``` swift
public func collectionView(_ collectionView: UICollectionView, layout collectionViewLayout: UICollectionViewLayout, minimumLineSpacingForSectionAt section: Int) -> CGFloat 
```

### `collectionView(_:layout:insetForSectionAt:)`

``` swift
public func collectionView(_ collectionView: UICollectionView, layout collectionViewLayout: UICollectionViewLayout, insetForSectionAt section: Int) -> UIEdgeInsets 
```

### `collectionView(_:layout:sizeForItemAt:)`

``` swift
public func collectionView(_ collectionView: UICollectionView, layout collectionViewLayout: UICollectionViewLayout, sizeForItemAt indexPath: IndexPath) -> CGSize 
```

### `collectionView(_:numberOfItemsInSection:)`

``` swift
public func collectionView(_ collectionView: UICollectionView, numberOfItemsInSection section: Int) -> Int 
```

### `collectionView(_:cellForItemAt:)`

``` swift
public func collectionView(_ collectionView: UICollectionView, cellForItemAt indexPath: IndexPath) -> UICollectionViewCell 
```

### `collectionView(_:willDisplay:forItemAt:)`

``` swift
public func collectionView(_ collectionView: UICollectionView, willDisplay cell: UICollectionViewCell, forItemAt indexPath: IndexPath) 
```

### `collectionView(_:didSelectItemAt:)`

``` swift
public func collectionView(_ collectionView: UICollectionView, didSelectItemAt indexPath: IndexPath) 
```

### `imagePickerController(_:didFinishPickingMediaWithInfo:)`

``` swift
public func imagePickerController(_ picker: UIImagePickerController, didFinishPickingMediaWithInfo info: [UIImagePickerController.InfoKey : Any]) 
```
