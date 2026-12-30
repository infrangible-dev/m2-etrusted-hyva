# Infrangible eTrusted Hyvä

Shows the rating and review widgets of `infrangible/m2-etrusted` in stores with a Hyvä theme.

## How it works

- The reviews are shown in a slider with CSS scroll snapping: they can be swiped, scrolled with the keyboard or changed
  with buttons. They do not move on their own.
- The trust mark is the image of the configuration of the base module.
- Hyvä uses the templates of this module instead of the ones of the base module (compatibility module fallback).
- Inline scripts are registered with the Content Security Policy of Hyvä, so the module also works with the CSP
  version of the theme.
- The styles are plain CSS for Tailwind CSS 3 (Hyvä 1.3) and 4 (Hyvä 1.4 and newer).

## Configuration

The module has no settings of its own, it uses the ones of `infrangible/m2-etrusted`.

## Requirements

- Magento Open Source or Adobe Commerce 2.4.6 or newer
- PHP 8.1 or newer
- Hyvä Theme 1.3.11 or newer
- `infrangible/m2-etrusted` 3.0

## Installation

```bash
composer require infrangible/m2-etrusted-hyva
bin/magento module:enable Infrangible_ETrustedHyva
bin/magento setup:upgrade
```

In production mode, also run `bin/magento setup:di:compile` and `bin/magento setup:static-content:deploy`.

Generate the styles of the Hyvä theme again afterwards (`bin/magento hyva:config:generate`, then `npm run build` in the
folder `web/tailwind` of the theme).

## License

Infrangible eTrusted Hyvä is licensed under the MIT License - see the LICENSE file for details.
