# letov-release

Minimal Arch/Manjaro-based release-identification package for LETOV OS

## Build

Edit the URLs and version in `root/usr/lib/os-release` and the version files,
then run:

```sh
makepkg -si
```

## Important

- The package installs `/usr/lib/os-release`. On Arch-based systems,
  `/etc/os-release` is normally a symlink to this file.
- `conflicts=('manjaro-release')` makes the package replace Manjaro's
  release-identification package. Check the package transaction before
  confirming it.
- This package does not rename every Manjaro component or remove Manjaro
  branding from other packages.
- Change the placeholder GitHub URLs before building.
