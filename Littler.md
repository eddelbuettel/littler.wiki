
## Miscellaneous

### Porting from `Rscript`

Per @jangorecki in [issue ticket #32](https://github.com/eddelbuettel/littler/issues/32) (and slightly edited)

```r
argv <- if (!exists("argv")) commandArgs(TRUE) else as.character(argv)
cat(str(argv))
q("no")
```