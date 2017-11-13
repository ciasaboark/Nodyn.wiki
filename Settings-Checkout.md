# Checkout Settings

# Require authorization to check out assets
#### Default `false`
If this setting is enabled the check-out workflow will require an authorized user to scan their identification before any asset check-outs are allowed (see `Authorizing groups` below).  If disabled the check-out workflow will skip the authorization step.

Requiring authorization may be superfluous if access to the host device is controlled via physical security (i.e. the tablet will remain behind a locked door or monitored by security cameras)

# Authorizing groups
#### Default `<none>`
This setting is only accessible if `Require authorization to check out assets` is disabled.  This setting controls which user groups are allowed to authorize asset check-outs.  Any user that belongs to a selected group may authorize asset check-outs.

***Note*** This preference is only viable once Nodyn has successfully synced with the backend system at least once.  If no groups are displayed please make sure to manually sync with the backend system.

# Allow all asset models
#### Default `true`
If enabled the asset check-outs will not be restricted by asset model.

# Allowed models
##### Default `<none>`
This setting is only accessible if `Allow all asset models` is disabled.  This setting controls which asset models are allowed to be checked out via this device.  If a user scans an asset model that is not selected they will receive an error indicating that check-outs are not permitted.

***Note*** This preference is only viable once Nodyn has successfully synced with the backend system at least once.  If no models are displayed please make sure to manually sync with the backend system.

# Require validation
#### Default `false`
If enabled users will be shown the asset EULA text at the end of the check-out procedure.  The users will be required to agree to the EULA via an `I agree` button click before an asset is considered checked-out.  A note will be added to the checkout record (if supported by the backend system) noting that the user agreed to the EULA text.  If this option is disabled assets will be considered checked-out immediately after the user scans their identification. See [[Checkout Workflow]] for more information on the asset checkout procedure.

# EULA text
#### Default
```
Equipment may be provided to certain employees for the purpose of performing job related tasks.
All employees receiving equipment must abide by this agreement.

Equipment may be checked out to employees in order to perform their assigned job duties. Equipment
shall not be used by non-employees or for non-work related purposes. By checking out the equipment
the employee certifies that he/she is authorized to check out the equipment and agrees to abide
by all posted responsibilities.
```

This preference is only accessible if `Require validation` is enabled.  This preference may be used to change the EULA text that is displayed at the end of the checkout procedure.  The default EULA text will be shown if this field is left blank.

# Deauthorize checkouts after inactivity
#### Default `false'
If enabled the check-out workflow will automatically terminate after a set period of inactivity (see `Inactivity limit`).  A timer will begin counting down as soon as the asset check-out workflow begins.  This timer will be reset every time an asset is scanned, an asset is removed from the check-out list, or user identification is scanned.  The countdown timer will only become visible once it reaches the half-way mark.

This setting may be helpful to avoid users accidentally leaving their authorization open.

# Inactivity limit
#### Default `5 minutes`
This setting controls the length of the inactivity countdown timer (in minutes).  The countdown timer will only become visible once it reaches the halfway mark and will automatically end the checkout workflow once the timer reaches zero.