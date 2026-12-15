# tizenbrew-tubi

A [TizenBrew](https://github.com/reisxd/TizenBrew) module that opens Tubi's own Samsung TV web app
(`https://ott-samsung.tubitv.com/`) on Samsung Tizen TVs whose app store won't install apps.

## Why

On some Samsung TVs running older firmware, every install from the Samsung app store fails
(error 102007), so the Tubi app cannot be installed. Tubi already serves its Samsung TV app as a
web page, and TizenBrew can open that page full screen with the remote working. This module is
the few lines that tell TizenBrew to do it.

## Install

1. Install TizenBrew on the TV (see its own instructions).
2. Open TizenBrew and press **GREEN** on the remote to open the Module Manager.
3. Add a GitHub module: `nviiiivn/tizenbrew-tubi`.
4. Tubi now appears in TizenBrew's list. Open it from there.

## How it works

`package.json` is a TizenBrew `mods` module: it names the page to open (`websiteURL`) and the remote
keys to pass through to it (play, pause, stop, rewind, fast-forward, previous, next and the four
colour buttons). `inject.js` is empty on purpose, because Tubi's TV page runs as it is.

## Tried on

A Samsung QN90D on older firmware, with TizenBrew 2.0.5. Other models running TizenBrew should
work the same way, but have not been tried.

## License

MIT
