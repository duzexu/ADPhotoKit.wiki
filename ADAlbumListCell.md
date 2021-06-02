# ADAlbumListCell

Cell for display album in album list controller.

``` swift
public class ADAlbumListCell: UITableViewCell, ADAlbumListCellConfigurable 
```

## Inheritance

[`ADAlbumListCellConfigurable`](./ADAlbumListCellConfigurable), `UITableViewCell`

## Properties

### `albumModel`

Album model to config cell interface.

``` swift
public var albumModel: ADAlbumModel!
```

### `style`

Album display style.

``` swift
public var style: ADPickerStyle! = .normal 
```

## Methods

### `configure(with:)`

Config cell with album model.

``` swift
public func configure(with model: ADAlbumModel) 
```

#### Parameters

  - model: Album info.

### `setSelected(_:animated:)`

``` swift
public override func setSelected(_ selected: Bool, animated: Bool) 
```

### `setAttributes(_:)`

You may specify the corner radius, title color, title font, count font, and count color properties for the cell in the attributes dictionary, using the keys found in `ADAlbumListCell.Key`.

``` swift
@objc
    public func setAttributes(_ attrs: [Key : Any]?) 
```

#### Parameters

  - attrs: Attributes dictionary.
