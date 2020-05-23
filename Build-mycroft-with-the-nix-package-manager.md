You can use the following `shell.nix`, to get all development dependencies
using the `nix-shell` command.

```nix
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

After the first start mycroft will download precise engine to `~/.mycroft/precise/precise-engine`.
This is a pre-compiled binary and needs to be patched with patchelf:

Save the following in `~/.mycroft/precise/precise-engine/shell.nix`:

```nix
with import <nixpkgs> {};
mkShell {
  buildInputs = [
    bashInteractive
    patchelf
  ];
  RPATH="${lib.getLib zlib}/lib";
}
```

Than run patchelf:

```console
$ ~/.mycroft/precise/precise-engine/shell.nix && nix-shell --run 'patchelf --set-interpreter "$(cat $NIX_CC/nix-support/dynamic-linker)" --set-rpath $RPATH ./precise-engine'
```
```