---
id: stati
name: Stati
urls:
  home: https://stati.jfoucher.com
  repository: https://github.com/jfoucher/stati
  docs: https://stati.jfoucher.com
category:
  - ssg
description: PHP static site generator that aims to build existing Jekyll sites with the same results.
status: stub
maintainer: Jonathan Foucher
maintainerType: individual
firstRelease: 2017
language: php
runtime:
  - php
hosting:
  - php
runtimeMin: php 7.1
templating: liquid
installMethod: composer global require, binary download
licenseModel: open-source
license: MIT
currentMajor: "0"
latestReleaseDate: 2019-05-28
githubStargazers: 24
packagistDownloads: 94
contributors: 1
packagistMonthlyDownloads: 10
addedAt: 2026-10-21
checkedAt: 2026-12-29
sources:
  - field: name
    url: https://stati.jfoucher.com
    checkedAt: 2026-12-29
  - field: urls
    url: https://stati.jfoucher.com
    checkedAt: 2026-12-29
  - field: urls
    url: https://api.github.com/repos/jfoucher/stati
    checkedAt: 2026-12-29
  - field: urls
    url: https://stati.jfoucher.com
    checkedAt: 2026-12-29
  - field: category
    url: https://stati.jfoucher.com
    checkedAt: 2026-12-29
  - field: maintainer
    url: https://github.com/jfoucher/stati/blob/0.5.8/LICENSE
    checkedAt: 2026-12-29
  - field: maintainerType
    url: https://github.com/jfoucher/stati/blob/0.5.8/LICENSE
    checkedAt: 2026-12-29
  - field: firstRelease
    url: https://api.github.com/repos/jfoucher/stati/releases
    checkedAt: 2026-10-21
  - field: language
    url: https://api.github.com/repos/jfoucher/stati
    checkedAt: 2026-12-29
  - field: runtime
    url: https://github.com/jfoucher/stati/blob/0.5.8/composer.json
    checkedAt: 2026-12-29
  - field: runtimeMin
    url: https://github.com/jfoucher/stati/blob/0.5.8/composer.json
    checkedAt: 2026-12-29
  - field: templating
    url: https://raw.githubusercontent.com/jfoucher/stati/master/README.md
    checkedAt: 2026-12-29
  - field: installMethod
    url: https://stati.jfoucher.com
    checkedAt: 2026-12-29
  - field: installMethod
    url: https://stati.jfoucher.com
    checkedAt: 2026-12-29
  - field: license
    url: https://github.com/jfoucher/stati/blob/0.5.8/composer.json
    checkedAt: 2026-12-29
  - field: currentMajor
    url: https://api.github.com/repos/jfoucher/stati/releases/latest
    checkedAt: 2026-12-29
  - field: latestReleaseDate
    url: https://api.github.com/repos/jfoucher/stati/releases/latest
    checkedAt: 2026-12-29
  - field: githubStargazers
    url: https://api.github.com/repos/jfoucher/stati
    checkedAt: 2026-12-29
  - field: contributors
    url: https://api.github.com/repos/jfoucher/stati/contributors
    checkedAt: 2026-12-29
  - field: packagistDownloads
    url: https://packagist.org/packages/stati/stati.json
    checkedAt: 2026-12-29
  - field: packagistMonthlyDownloads
    url: https://packagist.org/packages/stati/stati/stats.json
    checkedAt: 2026-10-25
ai: authored
npmWeeklyDownloads: null
---

Stati is a static site generator written in PHP. Its stated end goal is to build any existing Jekyll site with the same results. The [install guide](https://stati.jfoucher.com) describes running `stati build` in the website directory to generate the site, and `stati serve` to serve it locally.

## Worth knowing

The README says Stati is not entirely compatible with Jekyll, most notably because of missing Liquid filters.
