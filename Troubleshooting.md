## Default apps is missing

Clear the app list and restart RuneKit:

- Delete ~/.config/cupco.de/
- macOS only: Delete ~/Library/Preferences/cupco.de/RuneKit in addition to above

`~` represent your home folder, typically /home/<username> on Linux and /Users/<username> on macOS

## My screen is blacked / Overlay doesn't work

Linux:

1. Ensure that your window manager use compositing.
2. Use [MATE Desktop Environment](https://mate-desktop.org) and is not tested on any other window manager

## The app has been modified or damaged

Don't double click the app! Follow the installation instruction.

## runekit._resources is missing

Please follow the [[Installation Guide]] closely

## `ModuleNotFoundError: No module named 'numpy'`

Please follow the [[Installation Guide]] closely

## Clue solver is not working with `get_region_raw() missing 4 required positional arguments`

This is due to a bug in Alt1 wrapper library itself. Upstream has been notified.

As a workaround, upgrade to at least commit [8eab6d9d21e95928267f106cc30f6722231e943f](https://github.com/whs/runekit/commit/8eab6d9d21e95928267f106cc30f6722231e943f) as it would implement the missing API that would allow the wrapper library to use alternative codepath.

## Clue solver is not working with `Reduce of empty array with no initial value`

macOS: Known issue, use commit [https://github.com/whs/runekit/tree/0750ad3d7e42ee507f696e2fd362a3c153ac2b82](0750ad3d7e42ee507f696e2fd362a3c153ac2b82) which was the last known version tested on a Mac.    
May also occur in Linux when using AppImage up to and including [https://github.com/whs/runekit/releases/tag/continuous](Continuous Integration) - use commit [https://github.com/whs/runekit/tree/f9f02b11c815dcc2df83812f29f08d55cf549ab5](f9f02b11c815dcc2df83812f29f08d55cf549ab5) and build source instead.

## Crash in DgKey

Known issue that the overlay images are not retained. No fix is available at this time, although you could revert to [pre-overlayImage commit](2d36573285b87bef80fd255f6da07d1342f204a3)

## XP Counter in AfkScape is not working

Known issue due to unimplemented API. See [[App Compatibility]].

## Tools are blank / not loading
[Example Image](https://imgur.com/a/iWNNIO3)
(Unknown, contributions wanted)
