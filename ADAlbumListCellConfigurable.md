# ADAlbumListCellConfigurable

Use to define albumlist controller's tableView cell.

``` swift
public protocol ADAlbumListCellConfigurable 
```

## Requirements

### albumModel

Album model to config cell interface.

``` swift
var albumModel: ADAlbumModel! 
```

### style

Album display style.

``` swift
var style: ADPickerStyle! 
```

### configure(with:​)

Config cell with album model.

``` swift
func configure(with model: ADAlbumModel)
```

#### Parameters

  - model: Album info.
