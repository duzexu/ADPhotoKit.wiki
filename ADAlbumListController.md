# ADAlbumListController

``` swift
public class ADAlbumListController: UIViewController 
```

## Inheritance

`UITableViewDataSource`, `UITableViewDelegate`, `UIViewController`

## Properties

### `tableView`

``` swift
public var tableView: UITableView!
```

### `dataSource`

``` swift
public var dataSource: ADAlbumListDataSource!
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

### `tableView(_:numberOfRowsInSection:)`

``` swift
public func tableView(_ tableView: UITableView, numberOfRowsInSection section: Int) -> Int 
```

### `tableView(_:cellForRowAt:)`

``` swift
public func tableView(_ tableView: UITableView, cellForRowAt indexPath: IndexPath) -> UITableViewCell 
```

### `tableView(_:didSelectRowAt:)`

``` swift
public func tableView(_ tableView: UITableView, didSelectRowAt indexPath: IndexPath) 
```
