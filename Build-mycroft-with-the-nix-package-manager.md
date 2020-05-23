You can use the following `shell.nix`, to get all development dependencies
using the `nix-shell` command.

```
with import <nixpkgs> {};
mkShell {
  buildInputs = [
    git
    (python3.withPackages(ps: with ps; [setuptools pygobject3]))
    bashInteractive
    libffi
    libjpeg
    openssl
    bison
    swig
    glib
    portaudio
    mpg123
    flac
    curl
    libfann
    jq
    autoreconfHook
    alsaLib
    pkgconfig
    icu
  ];

  SOURCE_DATE_EPOCH = "1523278946";
}
```