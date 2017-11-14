# General Settings

## Device Name
#### Default `''`
Providing a device name is optional.  If a device name is provided it will be included in all email reports sent.  This name will also be included (where possible) in records send back to the backend system.  If a multiple devices will be used for check-outs and check-ins this setting can be useful to determine where a device physically is (or was).

## Kiosk Mode
#### Default `false`
When kiosk mode is enabled a password is required to be set.  This password will be required to access the settings activity.

Once kiosk mode is enabled other changes will take effect:
* All input from a hardware scanner will be ghosted.  Characters read will be replaced with a semi random sequence of '*'
* Warning dialogs for unknown users and assets will show a generic error message.
* On screen keyboard input is disabled during the check-out and check-in procedure.