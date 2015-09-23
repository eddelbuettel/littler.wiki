# Making R at the command Line nore productive and fun!

## Miscellaneous

### Porting from `Rscript`

Per @jangorecki in issue ticket #32

```r
if(!exists("argv")) argv = commandArgs(TRUE) else argv = as.character(argv)
cat(str(argv))
q("no")
```