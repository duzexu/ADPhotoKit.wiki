# Types

  - [ADAlbumListDataSource](./ADAlbumListDataSource):
    The data source of album controller. It get albums you request and reload the associate reloadable view when album changed.
  - [ADAssetBrowserDataSource](./ADAssetBrowserDataSource):
    The data source of browser controller. It reload the associate reloadable view when selet or deselect asset, browser index change, select order change.
  - [ADAssetListDataSource](./ADAssetListDataSource):
    The data source of asset model controller. It get assets you request and reload the associate reloadable view when assets changed.
  - [ADLocale](./ADLocale):
    Class for language localizable.
  - [ADPhotoKitConfiguration](./ADPhotoKitConfiguration):
    Class to modify ADPhotoKit's configuration.
  - [ADPhotoManager](./ADPhotoManager):
    Main manager class of ADPhotoKit Core. It provide a set of convenience methods to fetch asset from system album.
    You can use this class to fetch or save asset.
  - [ADAlbumModel](./ADAlbumModel):
    Model contain album info.
  - [ADAssetModel](./ADAssetModel):
    Model contain asset info.
  - [ADSelectAssetModel](./ADSelectAssetModel):
    Warp of select asset.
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
  - [ADImageSource](./ADImageSource):
    Image asset support browser.
  - [ADVideoSource](./ADVideoSource):
    Video asset support browser.
  - [ADAsset](./ADAsset):
    Asset support browser.
  - [ADLocale.LocaleKey](./ADLocale_LocaleKey):
    Key for localizable.
  - [ADPhotoSelectParams](./ADPhotoSelectParams):
    Params to control the asset select condition.
  - [ADThumbnailSelectStatus](./ADThumbnailSelectStatus):
    Represent thumbnail cell's select status.
  - [ADPhotoManager.AssetResultType](./ADPhotoManager_AssetResultType):
    Type of fetch result.
  - [ADAlbumType](./ADAlbumType):
    Album type.
  - [ADAssetModel.MediaType](./ADAssetModel_MediaType):
    Type of asset.
  - [ADPickerStyle](./ADPickerStyle):
    Style to display picker.
  - [ADThumbnailListCell.State](./ADThumbnailListCell_State):
    State of cell.
  - [ADThumbnailListCell.Appearance](./ADThumbnailListCell_Appearance):
    Appearance of cell.
  - [ADAlbumSelectOptions](./ADAlbumSelectOptions):
    Options to set the album type and order.
  - [ADAssetSelectOptions](./ADAssetSelectOptions):
    Options to control the asset select condition and ui.
  - [ADAssetBrowserOptions](./ADAssetBrowserOptions):
    Options to control the asset browser condition and ui.
  - [ADPhotoKitConfiguration.ThumbnailControllerLayout](./ADPhotoKitConfiguration_ThumbnailControllerLayout):
    Layout to control thumbnail controller collection appearance.
  - [ADThumbnailParams](./ADThumbnailParams):
    Parsing the input `Set<ADPhotoSelectParams>` to `ADThumbnailParams` and pass through the internal methods.

# Protocols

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
  - [ADAlertConfigurable](./ADAlertConfigurable):
    Protocol use to show alert.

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

# Extensions

  - [PHAsset](./PHAsset)
  - [UIImage](./UIImage)
  - [UIImageView](./UIImageView)
