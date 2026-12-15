---
id: phpwcms
name: phpwcms
urls:
  home: https://www.phpwcms.org/
  repository: https://github.com/slackero/phpwcms
  docs: https://docu.phpwcms.org/
category:
  - cms
description: Web-based content management system and CMS framework that runs on PHP and MySQL.
status: active
maintainer: Oliver Georgi
maintainerType: individual
language: php
runtime:
  - php
hosting:
  - php
runtimeMin: php 8.2
databases:
  - mysql
  - mariadb
adminUi: true
runsAs:
  - per-request
installMethod: git clone, composer install
licenseModel: open-source
license: GPL-2.0
currentMajor: "1"
latestReleaseDate: 2026-12-08
githubStargazers: 96
contributors: 8
social:
  forum: https://forum.phpwcms.org
addedAt: 2026-10-19
checkedAt: 2026-12-15
sources:
  - field: urls
    url: https://www.phpwcms.org/
    checkedAt: 2026-12-15
  - field: urls
    url: https://github.com/slackero/phpwcms
    checkedAt: 2026-12-15
  - field: urls
    url: https://docu.phpwcms.org/
    checkedAt: 2026-12-15
  - field: maintainer
    url: https://www.phpwcms.org/
    checkedAt: 2026-12-15
  - field: language
    url: https://github.com/slackero/phpwcms
    checkedAt: 2026-12-15
  - field: category
    url: https://www.phpwcms.org/
    checkedAt: 2026-12-15
  - field: runtime
    url: https://github.com/slackero/phpwcms/blob/v1.12.4/composer.json
    checkedAt: 2026-12-15
  - field: runtimeMin
    url: https://github.com/slackero/phpwcms/blob/v1.12.4/composer.json
    checkedAt: 2026-12-15
  - field: databases
    url: https://github.com/slackero/phpwcms/blob/v1.12.4/README.md
    checkedAt: 2026-12-15
  - field: adminUi
    url: https://github.com/slackero/phpwcms/blob/v1.12.4/README.md
    checkedAt: 2026-12-15
  - field: installMethod
    url: https://github.com/slackero/phpwcms/blob/v1.12.4/README.md
    checkedAt: 2026-12-15
  - field: runsAs
    url: https://github.com/slackero/phpwcms/blob/v1.12.4/README.md
    checkedAt: 2026-12-15
  - field: license
    url: https://github.com/slackero/phpwcms
    checkedAt: 2026-12-15
  - field: license
    url: https://github.com/slackero/phpwcms/blob/v1.12.4/LICENSE
    checkedAt: 2026-12-15
  - field: currentMajor
    url: https://api.github.com/repos/slackero/phpwcms/releases/latest
    checkedAt: 2026-12-15
  - field: latestReleaseDate
    url: https://api.github.com/repos/slackero/phpwcms/releases/latest
    checkedAt: 2026-12-15
  - field: githubStargazers
    url: https://github.com/slackero/phpwcms
    checkedAt: 2026-12-15
  - field: contributors
    url: https://github.com/slackero/phpwcms
    checkedAt: 2026-12-15
ai: authored
npmWeeklyDownloads: null
---

phpwcms is a web-based content management system and CMS framework that runs under PHP and MySQL or MariaDB. One installation serves both an administration backend and the public frontend.

The source is on [GitHub](https://github.com/slackero/phpwcms), and it is installed by cloning the repository and running composer install for its dependencies. Each request is handled by PHP under the web server, so no separate process stays running for the site.
