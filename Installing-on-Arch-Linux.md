Installation on arch Linux is similar to the  Fedora installation with some differences in the package naming.

# Troubleshooting installing on Arch Linux
This page is a draft, it will be updated with better information.

## ImageMagick 
You need to install [libmagick6](https://aur.archlinux.org/packages/libmagick6/) from AUR.
When running `bundle install`, you need to specify `PKG_CONFIG_PATH`.

```shell
PKG_CONFIG_PATH=/usr/lib/imagemagick6/pkgconfig bundle install
```