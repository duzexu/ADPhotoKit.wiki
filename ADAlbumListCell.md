# ADAlbumListCell

``` swift
public class ADAlbumListCell: UITableViewCell, ADAlbumListCellConfigurable 
```

## Inheritance

[`ADAlbumListCellConfigurable`](./ADAlbumListCellConfigurable), `UITableViewCell`

## Properties

### `albumModel`

``` swift
public var albumModel: ADAlbumModel!
```

### `style`

``` swift
public var style: ADPickerStyle! = .normal 
```

## Methods

### `configure(with:)`

``` swift
public func configure(with model: ADAlbumModel) 
```

### `setSelected(_:animated:)`

``` swift
public override func setSelected(_ selected: Bool, animated: Bool) 
```

### `setAttributes(_:)`

``` swift
@objc
    public func setAttributes(_ attrs: [Key : Any]?) 
```
