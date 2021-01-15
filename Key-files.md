These are the key repository folders for use by forecasting teams. We note that many teams will interact only with their own `data-processed` folder, while we provide additional template and validation code for information.

### `data-processed`
Contains forecast files in a standard format, submitted by teams via pull requests. 
* Sub-directories should be named in the format `data-processed/team-model`:
   * `team` is the team name and `model` is the name of your model
   * Both `team` and `model` should be less than 15 characters and not include hyphens
* Each sub-directory should contain: 
   * Metadata file
   * Set of forecasts
   * (Optional) License file

### `template`
Contains templates for submission and metadata files, and some auxiliary data sets (e.g. on FIPS codes).

### `code`
* `validation`: Python codes for automatic validation of data format. R code is available, but these may not always be in perfect sync with the authoritative Python checks.
