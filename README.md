**English** · [Magyar](README.hu.md)

# firefox-kpplify

A Safari-style `userChrome.css` for Firefox, made in July 2020. It streamlines the Firefox interface and is meant to fit [vinceliuice](https://github.com/vinceliuice)'s [WhiteSur](https://github.com/vinceliuice/WhiteSur-kde) KDE theme. It is built on the [Safari Adaptive Dark](https://addons.mozilla.org/en-US/firefox/addon/safari-adapt-dark/) Firefox theme.

Most of the CSS is collected from other authors; see [Credits](#credits).

![The userChrome.css in action](images/intro.png)

## What it changes

`chrome/userChrome.css` imports one module per change:

| Module | Effect |
| :-- | :-- |
| `centerurltext/` | Centres the address bar text when it is not focused |
| `findbar/` | Floating find bar at the top of the page |
| `hidetab/` | Hides the tab bar when only one tab is open |
| `hideui/` | Hides the main menu button |
| `privacyshield/` | Keeps the tracking protection (shield) icon visible |
| `tabbottom/` | Moves the tabs below the toolbar |
| `tabbrowser/` | Shows the tab close button only on hover |

`chrome/userContent.css` imports `scrollbar/`, which makes scrollbars thin and dark.

## Installation

1. In `about:config`, set `toolkit.legacyUserProfileCustomizations.stylesheets` to `true`.
2. Copy the `chrome` folder into your Firefox profile folder (shown in `about:support` under *Profile Folder*).
3. Restart Firefox.

See also the [userChrome.css guide](https://www.userchrome.org/how-create-userchrome-css.html). The CSS was written for Firefox as of mid-2020; later Firefox versions changed many of the selectors, so some modules may no longer work.

## Planned changes

Ideas that were not implemented are listed in [TODO.md](TODO.md).

## Credits

[COPYRIGHT.md](COPYRIGHT.md) lists the sources compiled into this file:

- [jdevlin](https://support.mozilla.org/en-US/user/jdevlin) – [Mozilla Support answer](https://support.mozilla.org/en-US/questions/1276775)
- [mrbiggs86](https://support.mozilla.org/en-US/user/mrbiggs86) – [Mozilla Support answer](https://support.mozilla.org/en-US/questions/1008218); original author of `hideui/`

The `findbar/`, `hidetab/`, `tabbottom/` and `tabbrowser/` modules come from [MrOtherGuy/firefox-csshacks](https://github.com/MrOtherGuy/firefox-csshacks) under the Mozilla Public License 2.0, as noted at the top of each file.

## Status

Archived. Kept for reference and not maintained.

## Licence

No licence file is included. My own changes are all rights reserved. The modules from firefox-csshacks are under the Mozilla Public License 2.0; the other borrowed parts remain under the terms of their authors and sources.

## Author

Armand Viktor Bozsik, compiling the work of the authors above.
