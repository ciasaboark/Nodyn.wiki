# Asset Settings

## Use asset status color
#### Default `false`
If checked the asset status color will be used in the asset details page as well as the asset list.

***Note*** For this setting to work the backend must provide status color information.  If no status colors are defined a default color will be used.

## Show assets of every status
#### Default `true`
If enabled the asset list will show every asset, regardless of that asset's status.  If you wish to restrict which assets show in the asset list disable this option and choose the desired status in the `Allowed Statuses` setting.

## Viewable statuses
#### Default `<none>`
This setting is disabled if `Show assets of every status` is enabled.  This setting controls which assets show in the asset list.  This setting can be useful if you wish to hide assets that have been archived or those out for repair.

***Note*** This preference is only viable once Nodyn has successfully synced with the backend system at least once.  If no statuses are displayed please make sure to manually sync with the backend system.

***Note*** This setting does not limit which status are allowed to be checked out.  See `Allowed status` setting for more information.

## Allow checkouts of every asset status
#### Default `true`
If enabled the asset status will not be considered during check-out.

***Note*** Backends may restrict what asset statuses are considered viable for check-out or check-in.  If this setting is left enabled Nodyn may allow assets to be checked out even though the backend will reject those check-outs during sync.  Please check your backend documentation for any status restrictions.

## Allowed statuses
#### Default `<none>`
This setting is disabled if `Allow checkouts of every asset status` is enabled.  This setting controls which asset statuses are considered viable for check-out.  Asset check-ins are not affected by this setting.  If a user scans an asset with a prohibited status they will receive a warning that the asset can not be checked out.

***Note*** This preference is only viable once Nodyn has successfully synced with the backend system at least once.  If no statuses are displayed please make sure to manually sync with the backend system.
