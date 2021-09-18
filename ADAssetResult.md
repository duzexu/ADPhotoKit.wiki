# ADAssetResult

Asset fetch result.

``` swift
public struct ADAssetResult 
```

## Properties

### `image`

Image fetch with asset. It's `nil` if `browserOpts` not contain `.fetchImage` or error occur when fetching.

``` swift
public var image: UIImage?
```

### `imageEditInfo`

<dl>
<dt><code>Module_ImageEdit</code></dt>
<dd>

Image edited info. It can be `nil` if image is not edit.

``` swift
public var imageEditInfo: ADImageEditInfo?
```

</dd>
</dl>
