# Troubleshooting installing on Mac OS X Big Sur 

This page is a draft, it will be updated with better information.

## Install Imagemagick 6 with homebrew

```
brew install imagemagick@6
```

## Direnv and environment variables

Add to your .envrc (if using direnv or similar)

```
export LDFLAGS="-L/usr/local/opt/imagemagick@6/lib"
export CPPFLAGS="-I/usr/local/opt/imagemagick@6/include"
export PKG_CONFIG_PATH="/usr/local/opt/imagemagick@6/lib/pkgconfig"
```

## Disable compiling errors

```
bundle config build.thin --with-cflags="-Wno-error=implicit-function-declaration"
bundle config build.github-markdown --with-cflags="-Wno-error=implicit-function-declaration"
```

