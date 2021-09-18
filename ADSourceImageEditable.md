# ADSourceImageEditable

`ImageEditTool` can confirm this protocol to add ability to modify the original image.

``` swift
public protocol ADSourceImageEditable 
```

## Requirements

### modifySourceImage

``` swift
var modifySourceImage: ((UIImage) -> Void)? 
```
