# Asset Settings

## Use asset status color
#### Default `false`
If checked the asset status color will be used in the asset details page as well as the asset list.

***Note*** For this setting to work the backend must provide status color information.  If no status colors are defined a default color will be used.

## Show assets of every status
#### Default `true`
If enabled the asset list will show every asset, regardless of that asset's status.  If you wish to restrict which assets show in the asset list disable this option and choose the desired status in the `Allowed Statuses` setting.

## Allowed statuses
#### Default `<none>`
This setting is disabled if `Show assets of every status` is enabled.  This setting controls which assets show in the asset list.  This setting can be useful if you wish to hide assets that have been archived or those out for repair.

***Note*** This setting does not limit which status are allowed to be checked out.  See the [[Checkout Settings|Settings Checkout]] page for more information.
