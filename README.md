# sail.el

NOAA tide and wind reports for sailors, right in Emacs.

## Installation

### From MELPA

```elisp
(use-package sail
  :ensure t)
```

### Manual

Clone this repository and add it to your `load-path`:

```elisp
(add-to-list 'load-path "/path/to/esail")
(require 'sail)
```

## Usage

- `M-x sail-get-tides` — Fetch the next 24 hours of high/low tide predictions.
- `M-x sail-get-wind` — Fetch the latest wind conditions.

## Customization

Run `M-x customize-group RET sail RET` to configure stations, or set them directly:

```elisp
(setq sail-tide-station '("Benicia" "9415111"))
(setq sail-wind-station '("Martinez" "9415102"))
```

Each station is a list of `(NAME ID)` where NAME is a label for display and ID is the NOAA station number.

### Finding station IDs

Browse NOAA stations at <https://tidesandcurrents.noaa.gov/stations.html>.

## License

GPL-3.0-or-later. See [LICENSE](LICENSE).
