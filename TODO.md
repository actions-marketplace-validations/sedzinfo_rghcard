# TODO

## Release 0.5.0

- **GitHub Marketplace**: tick "Publish this Action to the GitHub Marketplace" at
  https://github.com/sedzinfo/rghcard/releases/edit/v0.5.0. There is no API for it.

## Articles

- **Stars per day, not the time of each star**: since 0.5.0 the `stars` table of the history
  holds the stars of each repository per day, from GitHub's weekly star history (NEWS,
  `?rghcard_stats`), but Get started (`vignettes/rghcard.Rmd`, line 157: "the time of each star",
  line 163: "rghcard keeps only the time of each star") and Explore the data
  (`vignettes/explore-data.Rmd`, line 22: "each star with its time") still say that it keeps the
  time of each star. README.md lines 153 and 157 say the same.
