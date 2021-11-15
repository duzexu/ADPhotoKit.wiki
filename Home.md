# Types

  - [ADLocale](./ADLocale):
    Class for language localizable.
  - [ADPhotoKitConfiguration](./ADPhotoKitConfiguration):
    Class to modify ADPhotoKit's configuration.
  - [ADAlbumListDataSource](./ADAlbumListDataSource):
    The data source of album controller. It get albums you request and reload the associate reloadable view when album changed.
  - [ADAssetBrowserDataSource](./ADAssetBrowserDataSource):
    The data source of browser controller. It reload the associate reloadable view when selet or deselect asset, browser index change, select order change.
  - [ADAssetListDataSource](./ADAssetListDataSource):
    The data source of asset model controller. It get assets you request and reload the associate reloadable view when assets changed.
  - [ADPhotoManager](./ADPhotoManager):
    Main manager class of ADPhotoKit Core. It provide a set of convenience methods to fetch asset from system album.
    You can use this class to fetch or save asset.
  - [ADAlbumModel](./ADAlbumModel):
    Model contain album info.
  - [ADAssetModel](./ADAssetModel):
    Model contain asset info.
  - [ADSelectAssetModel](./ADSelectAssetModel):
    Wrap of select asset.
  - [ADAlbumListController](./ADAlbumListController):
    Controller to display albums.
  - [ADAssetBrowserController](./ADAssetBrowserController):
    Controller to browser asset in big mode.
  - [ADPhotoKitUI](./ADPhotoKitUI):
    Main class of ADPhotoKit UI. It provide methods to show asset picker or asset browser.
  - [ADPhotoKitConfig](./ADPhotoKitConfig):
    Parsing the input config to `ADPhotoKitConfig` and pass through the internal methods.
  - [ADThumbnailViewController](./ADThumbnailViewController):
    Controller to display assets in album.
  - [ADBrowserToolBarCell](./ADBrowserToolBarCell):
    Select preview view cell in browser controller.
  - [ADBrowserToolBarCell.Key](./ADBrowserToolBarCell_Key):
    Key for attribute.
  - [ADAddPhotoCell](./ADAddPhotoCell):
    Cell for add asset in thumbnail controller.
  - [ADAddPhotoCell.Key](./ADAddPhotoCell_Key):
    Key for attribute.
  - [ADAlbumListCell](./ADAlbumListCell):
    Cell for display album in album list controller.
  - [ADAlbumListCell.Key](./ADAlbumListCell_Key):
    Key for attribute.
  - [ADCameraCell](./ADCameraCell):
    Cell for take asset in thumbnail controller.
  - [ADCameraCell.Key](./ADCameraCell_Key):
    Key for attribute.
  - [ADThumbnailListCell](./ADThumbnailListCell):
    Cell for display asset in thumbnail controller.
  - [ADThumbnailListCell.Key](./ADThumbnailListCell_Key):
    Key for attribute.
  - [ADImageEditController](./ADImageEditController):
    Controller to edit image.
  - [ADStickerInteractView](./ADStickerInteractView):
    Shared view that you can add sticker to.
  - [ADStickerContentView](./ADStickerContentView):
    Sticker base content view that you can add to `ADStickerInteractView`.
  - [ADImageStickerContentView](./ADImageStickerContentView):
    Subclass of `ADStickerContentView`, Used to display image sticker.
  - [ADLocale.LocaleKey](./ADLocale_LocaleKey):
    Key for localizable.
  - [ADImageSource](./ADImageSource):
    Image asset support browser.
  - [ADVideoSource](./ADVideoSource):
    Video asset support browser.
  - [ADAsset](./ADAsset):
    Asset support browser.
  - [ADPhotoSelectParams](./ADPhotoSelectParams):
    Params to control the asset select condition.
  - [ADPhotoManager.AssetResultType](./ADPhotoManager_AssetResultType):
    Type of fetch result.
  - [ADAlbumType](./ADAlbumType):
    Album type.
  - [ADAssetModel.MediaType](./ADAssetModel_MediaType):
    Type of asset.
  - [ADAssetModel.SelectStatus](./ADAssetModel_SelectStatus):
    Represent asset select status.
  - [ADPickerStyle](./ADPickerStyle):
    Style to display picker.
  - [ADThumbnailListCell.State](./ADThumbnailListCell_State):
    State of cell.
  - [ADThumbnailListCell.Appearance](./ADThumbnailListCell_Appearance):
    Appearance of cell.
  - [ADInteractZIndex](./ADInteractZIndex):
    Tool's interaction view z-Index enum.
  - [ADInteractStrategy](./ADInteractStrategy):
    Tool's interaction view response strategy.
  - [ADInteractType](./ADInteractType):
    Tool's interaction gesture type.
  - [ADTextSticker.Style](./ADTextSticker_Style):
    Text sticker style.
  - [ADRotation](./ADRotation):
    Image rotation.
  - [ADPhotoKitConfiguration.ThumbnailControllerLayout](./ADPhotoKitConfiguration_ThumbnailControllerLayout):
    Layout to control thumbnail controller collection appearance.
  - [ADAlbumSelectOptions](./ADAlbumSelectOptions):
    Options to set the album type and order.
  - [ADAssetSelectOptions](./ADAssetSelectOptions):
    Options to control the asset select condition and ui.
  - [ADAssetBrowserOptions](./ADAssetBrowserOptions):
    Options to control the asset browser condition and ui.
  - [ADAssetResult](./ADAssetResult):
    Asset fetch result.
  - [ADConstraintParams](./ADConstraintParams):
    Parsing the input `Set<ADPhotoSelectParams>` to `ADConstraintParams` and pass through the internal methods.
  - [ADClipInfo](./ADClipInfo):
    Image clip info.
  - [ADTextSticker](./ADTextSticker):
    Text sticker info.
  - [ADImageEditTools](./ADImageEditTools):
    System defalut image edit tools.
  - [ADImageEditInfo](./ADImageEditInfo):
    Image edit info.
  - [ADImageStickerDataSource](./ADImageStickerDataSource):
    System image sticker select controller datasource.
  - [ADImageStickerDataSource.StickerItem](./ADImageStickerDataSource_StickerItem):
    Sticker item
  - [ADImageStickerDataSource.StickerSection](./ADImageStickerDataSource_StickerSection):
    Sticker section

# Protocols

  - [ADAlertConfigurable](./ADAlertConfigurable):
    Protocol use to show alert.
  - [ADAssetBrowsable](./ADAssetBrowsable):
    Represents an asset source for browser.
  - [ADDataSourceReloadable](./ADDataSourceReloadable):
    Associate reloadable view.
  - [ADAlbumListNavBarConfigurable](./ADAlbumListNavBarConfigurable):
    Use to define albumlist controller's navigation bar.
  - [ADAlbumListCellConfigurable](./ADAlbumListCellConfigurable):
    Use to define albumlist controller's tableView cell.
  - [ADThumbnailNavBarConfigurable](./ADThumbnailNavBarConfigurable):
    Use to define thumbnail controller's navigation bar.
  - [ADThumbnailToolBarConfigurable](./ADThumbnailToolBarConfigurable):
    Use to define thumbnail controller's tool bar.
  - [ADThumbnailCellConfigurable](./ADThumbnailCellConfigurable):
    Use to define thumbnail controller's collection view cell.
  - [ADBrowserCellConfigurable](./ADBrowserCellConfigurable):
    Use to define browser controller's collection view cell.
  - [ADImageBrowserCellConfigurable](./ADImageBrowserCellConfigurable):
    Use to define browser controller's image collection view cell.
  - [ADVideoBrowserCellConfigurable](./ADVideoBrowserCellConfigurable):
    Use to define browser controller's video collection view cell.
  - [ADBrowserNavBarConfigurable](./ADBrowserNavBarConfigurable):
    Use to define browser controller's navigation bar.
  - [ADBrowserToolBarConfigurable](./ADBrowserToolBarConfigurable):
    Use to define browser controller's tool bar.
  - [ADProgressConfigurable](./ADProgressConfigurable):
    Used to indicator a time-consuming operation's progress.
  - [ADProgressHUDConfigurable](./ADProgressHUDConfigurable):
    Used to indicator a time-consuming operation is in progress.
  - [ADImageEditToolCodable](./ADImageEditToolCodable):
    Use to save or revert edit tool info.
  - [ADImageEditTool](./ADImageEditTool):
    An `ADImageEditTool` would be used to edit image.
  - [ADSourceImageEditable](./ADSourceImageEditable):
    `ImageEditTool` can confirm this protocol to add ability to modify the original image.
  - [ADSourceImageModify](./ADSourceImageModify):
    `ImageEditTool` can confirm this protocol to add ability to do something when the original image is modify.
  - [ADToolConfigable](./ADToolConfigable):
    Use to control tool's setting config view.
  - [ADToolInteractable](./ADToolInteractable):
    Use to control tool's interaction view.
  - [ADImageStickerSelectConfigurable](./ADImageStickerSelectConfigurable):
    Use to define image sticker select controller.
  - [ADTextStickerEditConfigurable](./ADTextStickerEditConfigurable):
    Use to define text sticker edit controller.
  - [ADImageClipConfigurable](./ADImageClipConfigurable):
    Use to define Image clip controller.

# Global Typealiases

  - [ADAlbumListNavBarable](./ADAlbumListNavBarable):
    Albumlist controller's navigation bar.
  - [ADAlbumListCellable](./ADAlbumListCellable):
    Albumlist controller's tableView cell.
  - [ADThumbnailNavBarable](./ADThumbnailNavBarable):
    Thumbnail controller's navigation bar.
  - [ADThumbnailToolBarable](./ADThumbnailToolBarable):
    Thumbnail controller's tool bar.
  - [ADThumbnailCellable](./ADThumbnailCellable):
    Thumbnail controller's collection view cell.
  - [ADBrowserCellable](./ADBrowserCellable):
    Browser controller's collection view cell.
  - [ADImageBrowserCellable](./ADImageBrowserCellable):
    Browser controller's image collection view cell.
  - [ADVideoBrowserCellable](./ADVideoBrowserCellable):
    Browser controller's video collection view cell.
  - [ADBrowserNavBarable](./ADBrowserNavBarable):
    Browser controller's navigation bar.
  - [ADBrowserToolBarable](./ADBrowserToolBarable):
    Browser controller's tool bar.
  - [ADProgressableable](./ADProgressableable):
    View use to show download or loading progress.
  - [ADProgressHUDable](./ADProgressHUDable):
    View showed when load albums and assets or request images from assets.
  - [ADClipingInfo](./ADClipingInfo):
    Wrap of interaction view clip info.
  - [ADImageStickerSelectable](./ADImageStickerSelectable):
    Image sticker select controller.
  - [ADTextStickerColor](./ADTextStickerColor):
    Text sticker color.
  - [ADTextStickerEditable](./ADTextStickerEditable):
    Text sticker edit controller.
  - [ADImageClipable](./ADImageClipable):
    Image clip controller.

# Operators

  - [|-\>](./_-_)
  - [\*](./_)

# Extensions

  - [PHAsset](./PHAsset)
  - [UIImage](./UIImage)
  - [UIImageView](./UIImageView)
