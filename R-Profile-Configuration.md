### Pre-Choose CRAN Mirror

Setup `.Rprofile` file in home directory and have the following

```bash
local({
  r <- getOption("repos")
  r["CRAN"] <- "http://cran.cnr.berkeley.edu/"
  options(repos = r)
})
```

Source: https://www.r-bloggers.com/permanently-setting-the-cran-repository/