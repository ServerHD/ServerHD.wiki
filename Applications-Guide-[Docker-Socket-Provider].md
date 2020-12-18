The below topics work with the Docker Socket (TCP or UNIX) application provider, and also when combined with the Træfik v2 API provider.

## Hide app from dashboard (and api)

Simply add the label `shd.hidden=true` to each container you wish to hide. Or, you can hide all apps by default with the setting `defaultHidden` set as `true` in the provider's specific configuration. When this is set, you can unhide an app by setting it to have the label `shd.hidden=false` for each container.

## Only show app if the correct password has been entered

Simply add the label `shd.protected=true` to each container you wish to protect with a password. Or, you can protect all apps by default with the setting `defaultProtected` set as `true` in the provider's specific configuration. When this is set, you can unprotect an app by setting it to have the label `shd.protected =false` for each container.

Note, you must also set the ServerHD password too, or this setting will simply work the same as `hidden`.

## Change the icon for an app

ServerHD has a selection of default application icons that are selected based on an app's name. If you wish to manually select an icon, simply set the docker label `shd.icon=<icon name here>` for the container running that app, where the icon name is an icon that can be found on [this website](https://materialdesignicons.com).

