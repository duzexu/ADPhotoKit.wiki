# ADAssetBrowserController

Controller to browser asset in big mode.

``` swift
public class ADAssetBrowserController: UIViewController 
```

## Inheritance

[`ADAssetBrowserInteractiveTransitionDelegate`](./ADAssetBrowserInteractiveTransitionDelegate), [`ADAssetBrowserTransitionContextFrom`](./ADAssetBrowserTransitionContextFrom), `UICollectionViewDataSource`, `UICollectionViewDelegateFlowLayout`, `UINavigationControllerDelegate`, `UIViewController`

## Properties

### `dataSource`

The data source of browser assets.

``` swift
public var dataSource: ADAssetBrowserDataSource!
```

### `collectionView`

View to display asset.

``` swift
public var collectionView: UICollectionView!
```

### `prefersStatusBarHidden`

``` swift
public override var prefersStatusBarHidden: Bool 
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

### `didSelectsUpdate()`

Called when return to thumbnail controller. Subclass can override to refresh thumbnail controller.

``` swift
open func didSelectsUpdate() 
```

### `finishSelection()`

Called when finish selection. Subclass can override to do something.

``` swift
open func finishSelection() 
```

### `didImageEditInfoUpdate(_:)`

<dl>
<dt><code>Module_ImageEdit</code></dt>
<dd>

Called when image edit finished.

``` swift
open func didImageEditInfoUpdate(_ info: ADImageEditInfo) 
```

</dd>
</dl>

### `canSelectWithCurrentIndex()`

Indicated current asset can select or not. Subclass can override to do something.

``` swift
open func canSelectWithCurrentIndex() -> Bool 
```

#### Returns

If `true`, means you can select. Otherwise can't.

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

### `collectionView(_:didEndDisplaying:forItemAt:)`

``` swift
public func collectionView(_ collectionView: UICollectionView, didEndDisplaying cell: UICollectionViewCell, forItemAt indexPath: IndexPath) 
```

### `scrollViewDidScroll(_:)`

``` swift
public func scrollViewDidScroll(_ scrollView: UIScrollView) 
```

### `navigationController(_:animationControllerFor:from:to:)`

``` swift
public func navigationController(_ navigationController: UINavigationController, animationControllerFor operation: UINavigationController.Operation, from fromVC: UIViewController, to toVC: UIViewController) -> UIViewControllerAnimatedTransitioning? 
```

### `navigationController(_:interactionControllerFor:)`

``` swift
public func navigationController(_ navigationController: UINavigationController, interactionControllerFor animationController: UIViewControllerAnimatedTransitioning) -> UIViewControllerInteractiveTransitioning? 
```
