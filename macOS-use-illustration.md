The following was contributed by [Kyle Baron](https://github.com/kylebtwin) in response to [issue #66](https://github.com/eddelbuettel/littler/issues/66)


#### Figure out where littler is installed
```sh
kb-local ~ $ Rscript -e 'system.file(package = "littler")'
[1] "/Users/.../Rlibs/littler"
```

#### Make a link
```sh
kb-local ~ $ ln -s /Users/.../Rlibs/littler/bin/r /usr/local/bin/lr
```

```sh
kb-local ~ $ ll /usr/local/bin/lr
... admin  32 Jan 28 14:16 /usr/local/bin/lr -> /Users/.../Rlibs/littler/bin/r
```


#### Test it out

```sh
kb-local ~ $ lr -e "print(.Platform)"
$OS.type
[1] "unix"

$file.sep
[1] "/"

$dynlib.ext
[1] ".so"

$GUI
[1] "unknown"

$endian
[1] "little"

$pkgType
[1] "mac.binary.el-capitan"

$path.sep
[1] ":"

$r_arch
[1] ""

```