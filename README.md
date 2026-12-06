# Patches for the M3E desktop (not upstream)

This branch carries a small set of local patches on top of **ubuntu/dash-to-dock** `extensions.gnome.org-v110`. It is a fork kept for people who want
the same behaviour; it is **not** a contribution and not a replacement for the original project: install the original
from extensions.gnome.org or its own releases unless you want these changes. Credit and licence stay with the upstream authors.

Why a fork and not a pull request: some changes depend on a locally patched GNOME Shell (start-up order, start-up animation), or declare unlock-dialog for ordering reasons, which extensions.gnome.org review refuses; the four general fixes are open as pull requests ubuntu/dash-to-dock#2812 to #2815 and will be dropped here when merged.

What the branch adds:

- fileManager1API: do not auto-start the file manager (PR #2812)
- appIconsDecorator: keep indicators across an app grid redisplay (PR #2813)
- utils: keep injections other extensions stacked on top of ours (PR #2814)
- docking: do not tag the dock with 'overview' (PR #2815)
- docking: start-up order, lock-screen order and a pointer-on-neighbouring-monitor rule (local only; the last one was never seen working on stacked monitors)


The patches were written with an AI assistant (Claude, Anthropic) and reviewed and tested by their submitter on GNOME Shell 51
(Debian). They were not tested on other setups. Every commit on the branch is one patch; `git log extensions.gnome.org-v110..HEAD` lists them.

---

# Dash to Dock
![screenshot](https://github.com/micheleg/dash-to-dock/raw/master/media/screenshot.jpg)

## A dock for the GNOME Shell
This extension enhances the dash moving it out of the overview and transforming it in a dock for an easier launching of applications and a faster switching between windows and desktops without having to leave the desktop view.

[<img src="https://micheleg.github.io/dash-to-dock/media/get-it-on-ego.png" height="100">](https://extensions.gnome.org/extension/307/dash-to-dock)

For additional installation instructions and more information visit [https://micheleg.github.io/dash-to-dock/](https://micheleg.github.io/dash-to-dock/).

## Installation from source

The extension can be installed directly from source, either for the convenience of using git or to test the latest development version. Clone the desired branch with git

### Build Dependencies

To compile the stylesheet you'll need an implementation of SASS. Dash to Dock supports `dart-sass` (`sass`), `sassc`, and `ruby-sass`. Every distro should have at least one of these implementations, we recommend using `dart-sass` (`sass`) or `sassc` over `ruby-sass` as `ruby-sass` is deprecated.

By default, Dash to Dock will attempt to build with `sassc`. To change this behavior set the `SASS` environment variable to either `dart` or `ruby`.

```bash
export SASS=dart
# or...
export SASS=ruby
```

### Building

Clone the repository or download the branch from github. A simple Makefile is included.

Next use `make` to install the extension into your home directory. A Shell reload is required <kbd>Alt</kbd> + <kbd>F2</kbd> <kbd>r</kbd> <kbd>Enter</kbd> under Xorg or under Wayland you may have to logout and login. The extension has to be enabled  with *gnome-extensions-app* (GNOME Extensions) or with *dconf*.

```bash
git clone https://github.com/micheleg/dash-to-dock.git
make -C dash-to-dock install
```

If `msgfmt` is not available on your system, you will see an error message like the following:

```bash
make: msgfmt: No such file or directory
```

In this case install the `gettext` package from your distribution's repository.


## Bug Reporting

Bugs should be reported to the Github bug tracker [https://github.com/micheleg/dash-to-dock/issues](https://github.com/micheleg/dash-to-dock/issues).

## License
Dash to Dock Gnome Shell extension is distributed under the terms of the GNU General Public License,
version 2 or later. See the COPYING file for details.
