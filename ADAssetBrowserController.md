# ADAssetBrowserController

``` swift
public class ADAssetBrowserController: UIViewController 
```

## Inheritance

[`ADAssetBrowserInteractiveTransitionDelegate`](./ADAssetBrowserInteractiveTransitionDelegate), [`ADAssetBrowserTransitionContextFrom`](./ADAssetBrowserTransitionContextFrom), `UICollectionViewDataSource`, `UICollectionViewDelegateFlowLayout`, `UINavigationControllerDelegate`, `UIViewController`

## Properties

### `dataSource`

dataSource

``` swift
public var dataSource: ADAssetBrowserDataSource!
```

### `collectionView`

ui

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

``` swift
open func didSelectsUpdate() 
```

### `finishSelection()`

``` swift
open func finishSelection() 
```

### `canSelectWithCurrentIndex()`

``` swift
open func canSelectWithCurrentIndex() -> Bool 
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
