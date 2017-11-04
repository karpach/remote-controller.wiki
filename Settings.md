![Settings Dialog Window](https://github.com/karpach/remote-controller/blob/master/Screenshots/Settings.png)

The secret code field is the optional field. If specified it will be used as an URL prefix.

Example:

http://remote-host-name:5001/secret-code/F6BB0695-1FE6-4DCD-AB20-0AEEBAFB6330

The remote port field is a required field.

The remote commands grid is auto-populated from Plugins folder. The application comes with Karpach.Remote.Commander pack of commands. It is possible to develop your own commands. See Karpach.Remote.Commands implementation for implementation reference.

Add button adds an additional copy of command, which can be configured separately.

Remove button deletes not needed a copy of command.

URL button copies a command URL to the clipboard, so it can be used in other places for automation (e.g. IFTTT).
