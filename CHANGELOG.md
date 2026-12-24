# CHANGELOG

## 23 Dec 2026

* Turned off certificate verification. Since about 27 November 2026 the
  site's certificate chain needs a root certificate that morph.io doesn't
  have, so every run failed with "certificate verify failed". See
  https://github.com/planningalerts-scrapers/issues/issues/1512

## 31 Oct 2026

* Rewrote the scraper in Ruby, as morph.io no longer runs PHP. It now scrapes
  this month and last month, and applications on public notification with
  their notification dates. See
  https://github.com/planningalerts-scrapers/issues/issues/1460

## 27 Jan 2025 - Ian Heggie

* Manually replaced missing package https://github.com/monkeysuffrage/phpuri.git
  with https://github.com/XSIRIX/phpuri.git
