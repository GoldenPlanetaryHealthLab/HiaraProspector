# Symlink Google Drive Data Space to Local Data Directory

This function creates a symbolic link from a Google Drive data space
(specified in a config file) to a local "data" directory. It checks for
the existence of the Google Drive path and the local data directory,
creates the local directory if it does not exist, and then creates the
symlink.

## Usage

``` r
link_inputs(cfg_path)
```

## Arguments

  - cfg\_path:
    
    Character. Path to the configuration file containing the Google
    Drive data space path.

## Value

Logical. Returns TRUE if the linking is successful; otherwise, stops
with an error.

## Examples

``` r
if (FALSE) { # \dontrun{
link_inputs("config.yml")
} # }
```
