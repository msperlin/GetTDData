# Changelog

## Version 1.7.2.9000 (development version)

- hardened
  [`td_get2()`](https://msperlin.github.io/GetTDData/reference/td_get2.md):
  downloaded/local CSV files are now validated (header and content)
  before replacing the cache, so HTML error pages, rate-limit responses
  and truncated downloads raise a clear error instead of silently
  returning (and caching) an empty data set
- [`td_get2()`](https://msperlin.github.io/GetTDData/reference/td_get2.md)
  cache is now tagged with its data source and format version; a cache
  produced from a different `dataset_url` is no longer reused
- [`td_get2()`](https://msperlin.github.io/GetTDData/reference/td_get2.md)
  reuses an already validated CSV from the same day instead of
  downloading it again, and falls back to the cached data (instead of
  erroring) when `force_download = TRUE` fails
- [`td_get2()`](https://msperlin.github.io/GetTDData/reference/td_get2.md)
  now retries downloads (3 attempts with backoff) and sends a package
  user agent, mitigating intermittent 429/connection reset errors from
  the portal
- [`td_get2()`](https://msperlin.github.io/GetTDData/reference/td_get2.md)
  no longer silently falls back to the default CKAN resource when an
  arbitrary `dataset_url` cannot be resolved; the fallback is restricted
  to the Tesouro Transparente portal and emits a warning
- [`td_get2()`](https://msperlin.github.io/GetTDData/reference/td_get2.md)
  asset code validation and filtering now share a single alias map,
  fixing the misleading list of valid codes in the error message and
  removing dead filtering code
- [`td_get2()`](https://msperlin.github.io/GetTDData/reference/td_get2.md)
  validates `first_year`/`last_year` and warns when the filters return
  no rows
- fixed
  [`td_get()`](https://msperlin.github.io/GetTDData/reference/td_get.md)
  documentation pointing to an unreleased
  [`td_get2()`](https://msperlin.github.io/GetTDData/reference/td_get2.md)
- removed the optional MCP server (`mcp_server()`, `mcp_tools()`, and
  the bundled `inst/mcp/tools.R` definitions) along with the `mcptools`,
  `ellmer`, and `jsonlite` suggested dependencies
- all internet-dependent tests now skip on CRAN and when offline (via
  [`testthat::skip_if_offline()`](https://testthat.r-lib.org/reference/skip.html)
  and
  [`testthat::skip_on_cran()`](https://testthat.r-lib.org/reference/skip.html)),
  while still running under `covr`

## Version 1.7.2 (2026-10-13)

CRAN release: 2026-10-23

- added an optional Model Context Protocol (MCP) server that exposes a
  curated set of package functions
  ([`td_get2()`](https://msperlin.github.io/GetTDData/reference/td_get2.md),
  [`td_get_current()`](https://msperlin.github.io/GetTDData/reference/td_get_current.md),
  [`get_yield_curve()`](https://msperlin.github.io/GetTDData/reference/get_yield_curve.md),
  [`get_asset_info()`](https://msperlin.github.io/GetTDData/reference/get_asset_info.md),
  [`get_td_names()`](https://msperlin.github.io/GetTDData/reference/get_td_names.md))
  as LLM-callable tools via `mcp_server()` and `mcp_tools()`; requires
  the suggested `mcptools`, `ellmer`, and `jsonlite` packages

## Version 1.7.1 (2026-09-10)

CRAN release: 2026-09-10

- added
  [`td_get2()`](https://msperlin.github.io/GetTDData/reference/td_get2.md)
  to retrieve bond data from the Tesouro Transparente CKAN portal
  (<https://www.tesourotransparente.gov.br/ckan/dataset/taxas-dos-titulos-ofertados-pelo-tesouro-direto>)
  with columns matching
  [`td_get()`](https://msperlin.github.io/GetTDData/reference/td_get.md)
- updated
  [`td_get_current()`](https://msperlin.github.io/GetTDData/reference/td_get_current.md)
  to use
  [`td_get2()`](https://msperlin.github.io/GetTDData/reference/td_get2.md)
  and fetch live daily prices without deprecation warnings
- fixed
  [`get_yield_curve()`](https://msperlin.github.io/GetTDData/reference/get_yield_curve.md)
  (and
  [`get.yield.curve()`](https://msperlin.github.io/GetTDData/reference/get_yield_curve.md))
  on Windows by specifying `Latin1` encoding when parsing Anbima HTML
  tables, adding browser request headers, an SSL certificate fallback,
  and sanitized date extraction
- deprecated
  [`td_get()`](https://msperlin.github.io/GetTDData/reference/td_get.md)
  using
  [`lifecycle::deprecate_warn()`](https://lifecycle.r-lib.org/reference/deprecate_soft.html)
  due to the closure of the Tesouro Direto data application in August
  2026; users should use
  [`td_get2()`](https://msperlin.github.io/GetTDData/reference/td_get2.md)

## Version 1.7.0 (2026-08-29)

CRAN release: 2026-08-29

- restored and fixed
  [`td_get_current()`](https://msperlin.github.io/GetTDData/reference/td_get_current.md)
  to reliably fetch daily current prices and yields from Tesouro Direto
  using current-year asset files
- added
  [`get_asset_info()`](https://msperlin.github.io/GetTDData/reference/get_asset_info.md)
  helper function providing bond metadata (indexer, coupon structure,
  descriptions)
- added visualization functions
  [`plot_yield_curve()`](https://msperlin.github.io/GetTDData/reference/plot_yield_curve.md)
  and
  [`plot_td_series()`](https://msperlin.github.io/GetTDData/reference/plot_td_series.md)
  built on `ggplot2`
- added `.rds` file caching for parsed Excel files to accelerate data
  loading on repeat reads
- added option for user-persistent caching in
  [`get_cache_folder()`](https://msperlin.github.io/GetTDData/reference/get_cache_folder.md)
  via [`tools::R_user_dir`](https://rdrr.io/r/tools/userdir.html) or
  `options(GetTDData.persistent_cache = TRUE)`
- standardized all function outputs
  ([`td_get()`](https://msperlin.github.io/GetTDData/reference/td_get.md),
  [`get_yield_curve()`](https://msperlin.github.io/GetTDData/reference/get_yield_curve.md),
  [`td_get_current()`](https://msperlin.github.io/GetTDData/reference/td_get_current.md))
  to return `tibble` data frames (`tbl_df`)
- updated
  [`get_td_names()`](https://msperlin.github.io/GetTDData/reference/get_td_names.md)
  with support for `NTN-B1` (covering RendA+ and Educa+ instruments) and
  optional `online` CDN check
- fixed dead `return(TRUE)` statement in
  [`td_get()`](https://msperlin.github.io/GetTDData/reference/td_get.md)
- guarded
  [`covr::in_covr()`](https://covr.r-lib.org/reference/in_covr.html)
  checks in test suite to prevent test failures when `covr` package is
  missing

## Version 1.6.0 (2026-06-04)

CRAN release: 2026-06-04

- implemented parallel file downloading using
  [`curl::multi_download`](https://rdrr.io/pkg/curl/man/multi_download.html)
  to speed up asset fetching
- implemented safe parallel sheet parsing using socket clusters
  (`makeCluster` and `parLapply`), improving read speed and preventing
  C++ fork deadlocks
- optimized sheet-reading loop by accumulating data frames in a list and
  calling `bind_rows` once
- vectorized date parsing in `td_get` to avoid row-by-row `sapply` calls
- renamed
  [`get.yield.curve()`](https://msperlin.github.io/GetTDData/reference/get_yield_curve.md)
  to
  [`get_yield_curve()`](https://msperlin.github.io/GetTDData/reference/get_yield_curve.md)
  and provided a deprecated dot-case wrapper for backward compatibility
- removed unused package dependency `purrr` from DESCRIPTION Imports
- removed unused package dependency `lubridate` from DESCRIPTION
  Suggests and replaced with base R equivalents in tests
- converted all internal dot-case variables and column names
  (e.g. `n.biz.days`, `ref.date`, `current.date`, `possible.names`) to
  snake_case
- fixed and corrected roxygen2 documentation inconsistency details for
  parameters and return values

## Version 1.5.7 (2025-05-19)

CRAN release: 2025-05-19

- removed use of pkg humanize (will be removed from cran)

## Version 1.5.6 (2024-08-20)

CRAN release: 2024-08-20

- fixed bug at td_get_current(), the api endpoint is no longer
  available.

## Version 1.5.5 (2024-04-11)

CRAN release: 2024-04-11

- added td_get_current(), for fetching current TD prices from the
  website.

## Version 1.5.4 (2023-05-15)

CRAN release: 2023-05-15

- fixed issue with CRAN check. The vignette could fail in CHECK. The
  vignettes were deleted and the content is now part of Readme.Rmd file,
  which compiles locally.
- set dependency for R \> 4.1.0

## Version 1.5.3 (2023-01-24)

- deprecated functions download.TD.data() and read.TD.files(). Both are
  replaced by td_get()

## Version 1.5.2 (2023-01-01)

CRAN release: 2023-01-06

- it now fails gracefuly when download of files fails.

## Version 1.5.1 (2022-05-11)

CRAN release: 2022-05-11

- implemented change for bizdays::holidaysANBIMA (see [issue
  10](https://github.com/msperlin/GetTDData/issues/10))

## Version 1.5.0 (2022-04-28)

- improved github actions by adding codecov, pkgdown and LICENSE
- added new tests and functions
- removed arguments “maturity” and “asset.codes” from `read.TD.files`
  function

## Version 1.4.5 (2022-04-06)

CRAN release: 2022-04-06

- Fixed issue in download related to product NTN-principal
  [issue](https://github.com/msperlin/GetTDData/issues/8)
  [\#8](https://github.com/msperlin/GetTDData/issues/8)
- removed “Date” from DESCRIPTION file (seems to be standard now)
- increases min R version in DESCRIPTION to 4.0.0
- improved github actions by adding codecov and pkgdown

## Version 1.4.4 (2022-03-02)

CRAN release: 2022-03-02

- Fixed issue in cran check for oldrel (use of new pipeline operator,
  which is not available prior to R \< 4.1)

## Version 1.4.3 (2022-02-18)

CRAN release: 2022-02-21

- Major change in urls from Tesouro Direto (See
  [issue](https://github.com/msperlin/GetTDData/pull/5/)
  [\#5](https://github.com/msperlin/GetTDData/issues/5))
- Fixed issue with get.yield.curve()
- Fixed issue with yields equal to 0 (see
  [issue](https://github.com/msperlin/GetTDData/issues/3/)
  [\#3](https://github.com/msperlin/GetTDData/issues/3))

## Version 1.4.2 (2019-10-01)

CRAN release: 2019-10-01

- Found an alternative address from Anbima. (see
  [issue](https://github.com/msperlin/GetTDData/issues/1/)
  [\#1](https://github.com/msperlin/GetTDData/issues/1))

## Version 1.4.1 (2019-07-11)

CRAN release: 2019-07-15

- Fixed bug in yield function (anbima site is down…). Need to find an
  alternative.

## Version 1.4 (2019-04-02)

CRAN release: 2019-04-02

- Fixed bug in name importing of spreadsheets
- Prices and yield are now cleaned (no values equal to zero)

## Version 1.3 (2017-09-14)

CRAN release: 2017-09-14

- Added function for downloading current yield curve from Anbima
- Fixed typos in vignettes
- dev version now in github
- fixed bug for names of NTN-Principal

## Version 1.2.5 (2016-11-07)

CRAN release: 2016-11-08

- Added the maturities of the instruments as an extra column in the
  dataframe

## Version 1.2.4 (2016-08-15)

CRAN release: 2016-08-16

- The package CHECK process no longer depends on the avaibility of
  Tesouro Direto website. All needed files are now local

## Version 1.2.3 (2016-05-22)

CRAN release: 2016-05-24

- Fixed bug in html download. Now using a new function and a new
  algorithm to try the download 10 times before throwing an error

## Version 1.2.2 (2016-05-22)

CRAN release: 2016-05-22

- The html structure of the Tesouro Website has changed and that
  resulted in CHECK errors in the package. This update fixed it.
- Fixed TD names in read function (TD website is a mess!)
- Now also using input asset.codes in read function

## Version 1.2.1 (2016-05-04)

CRAN release: 2016-05-04

``` R
- Fixed bug in read.td.files (it was not reading data after 2012 because of change of output type given switch from xlsx:read.xlsx to readxl::read_excel)
```

## Version 1.2 (2016-04-29)

CRAN release: 2016-04-30

``` R
- Now using readxl::read_excel, a better excel reader, FASTER and without the java requirements
- Additional error checks
```

## Version 1.1.0 (2016-04-12)

``` R
- Added a test for internet connection
- Added a new option for overwriting or not the downloaded excel files (saves a lot of time for large batch downloads!)
- Fixed typos and improved the text in the vignette
```

## Version 1.0.0 - Initial version (2016-02-10)
