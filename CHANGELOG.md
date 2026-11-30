# Changelog

## [1.9.0](https://github.com/woldtwerk-websites/scaffold/compare/v1.8.0...v1.9.0) (2026-11-30)


### Features

* :sparkles: add canvas skills ([e068027](https://github.com/woldtwerk-websites/scaffold/commit/e06802700271fc8bfda007863b92fe082d8d4459))

## [1.8.0](https://github.com/woldtwerk-websites/scaffold/compare/v1.7.0...v1.8.0) (2026-11-30)


### Features

* automerge lock file maintenance and drop the duplicate Drupal patch rule ([c53a88a](https://github.com/woldtwerk-websites/scaffold/commit/c53a88a5867a963b5ef86221da400d3102c64b31))

## [1.7.0](https://github.com/woldtwerk-websites/scaffold/compare/v1.6.2...v1.7.0) (2026-11-21)


### Features

* set cache lifetimes for static files served by FrankenPHP in DDEV ([8ef6ae1](https://github.com/woldtwerk-websites/scaffold/commit/8ef6ae16a7ce246132cd2a0aa8acb9379078f87b))


### Bug Fixes

* cache all static files for one year in DDEV ([bc4251f](https://github.com/woldtwerk-websites/scaffold/commit/bc4251f53ba6f2b5d2df65ef3b0e23fcd22674c2))

## [1.6.2](https://github.com/woldtwerk-websites/scaffold/compare/v1.6.1...v1.6.2) (2026-11-20)


### Bug Fixes

* limit vp test to the project's custom modules and themes ([bab58d4](https://github.com/woldtwerk-websites/scaffold/commit/bab58d4f5cb158789de493a4fa29efe09e705472))

## [1.6.1](https://github.com/woldtwerk-websites/scaffold/compare/v1.6.0...v1.6.1) (2026-11-19)


### Bug Fixes

* make scaffold assets formatter-stable for project pre-commit hooks ([fe6ad20](https://github.com/woldtwerk-websites/scaffold/commit/fe6ad20b3b0959475dc11b1bb4eb493f6b11abd0))

## [1.6.0](https://github.com/woldtwerk-websites/scaffold/compare/v1.5.0...v1.6.0) (2026-11-19)


### Features

* add db-snapshot composite action for the scrubbed production dump ([b41e573](https://github.com/woldtwerk-websites/scaffold/commit/b41e57369edcaf041f3ebee96528f1c238a328ec))
* alias build to typecheck so the shared CI default works ([53e5144](https://github.com/woldtwerk-websites/scaffold/commit/53e5144cd2c5b06c44069842efef0539f30d4164))
* move the Drupal CI reusable workflow here from renovate-config ([cb3ed3a](https://github.com/woldtwerk-websites/scaffold/commit/cb3ed3a6e50c5602e108f9bb8bf4cfd90885568c))
* point scaffold CI assets at the moved Drupal CI workflow ([c35ea96](https://github.com/woldtwerk-websites/scaffold/commit/c35ea9680ce6df33240a06aeef15b28b15edb51f))


### Bug Fixes

* port the upstream CI speed-ups lost in the workflow move ([7bd9b6f](https://github.com/woldtwerk-websites/scaffold/commit/7bd9b6f46b3cbb2037e78cbfd13dcf45c4d25d29))

## [1.5.0](https://github.com/woldtwerk-websites/scaffold/compare/v1.4.1...v1.5.0) (2026-11-19)


### Features

* :sparkles: batman ([9404c0b](https://github.com/woldtwerk-websites/scaffold/commit/9404c0b1d0caa171570080d6700b90dbed1e3264))
* :sparkles: deploy Renovate updates without approval ([d17df82](https://github.com/woldtwerk-websites/scaffold/commit/d17df8297d6b9c09050a721c178bce1a309a17e1))
* :sparkles: drush commands to check and pull the CI database snapshot ([c3d1598](https://github.com/woldtwerk-websites/scaffold/commit/c3d15985cca97910c5da5f48bf2104ee9564a096))
* :sparkles: release the scaffold as the composer package woldtwerk-websites/scaffold ([0bfe388](https://github.com/woldtwerk-websites/scaffold/commit/0bfe38840c8d8a985b46080ccbf80a9d56892787))
* :sparkles: scaffold the AGENTS.md agent guidance ([f8e7482](https://github.com/woldtwerk-websites/scaffold/commit/f8e7482ec71faf05de39ad5cb31c3cc00f7cfc74))
* :sparkles: scaffold the deploy hooks, deployer, systemd units, AI skill and private directory ([d1fb85a](https://github.com/woldtwerk-websites/scaffold/commit/d1fb85a3007481ae7214a052563336d2f8d146f0))
* :sparkles: scaffold the opencode GitHub workflow and CI site install script ([bb2e1a8](https://github.com/woldtwerk-websites/scaffold/commit/bb2e1a89e43e32c6a2b39d500ee49bc6640095d3))
* :sparkles: setup-vp in deploy, workflows and renovate in scaffold [skip ci] ([03b928f](https://github.com/woldtwerk-websites/scaffold/commit/03b928fd1d0d68dfc48683d46402e407274a59be))
* :sparkles: update drupal skill ([a234d42](https://github.com/woldtwerk-websites/scaffold/commit/a234d42dc627fd699dfd2d61d010e54badebf7fb))
* :sparkles: vite+ via ddev addon, shared pnpm store, scaffold [skip ci] ([312b8b4](https://github.com/woldtwerk-websites/scaffold/commit/312b8b4d63c2093e904ccd1618241997e177ea36))


### Bug Fixes

* :bug: kalender ohne eigenes updateSize ([436a081](https://github.com/woldtwerk-websites/scaffold/commit/436a08172a4bb8737dfa079cbd68034ae20d1561))
* :wrench: drop platformAutomerge from the scaffolded renovate.json, so composer install stops reverting it ([0968a75](https://github.com/woldtwerk-websites/scaffold/commit/0968a75280fcd1798e1bf4820acacf41f6a5d892))
* :wrench: drop the misc/scaffold paths, the scaffold now lives in its own package ([239476d](https://github.com/woldtwerk-websites/scaffold/commit/239476d987669969919af0b7ab466a49e431e90d))


### Performance Improvements

* :zap: check runtime changes before CI in promote workflow and fast-track Drupal patches ([99255fa](https://github.com/woldtwerk-websites/scaffold/commit/99255faa8670d77a1ca34c9189cdd498a8450a2f))

## [1.4.1](https://github.com/woldtwerk-websites/scaffold/compare/v1.4.0...v1.4.1) (2026-11-18)


### Performance Improvements

* :zap: check runtime changes before CI in promote workflow and fast-track Drupal patches ([99255fa](https://github.com/woldtwerk-websites/scaffold/commit/99255faa8670d77a1ca34c9189cdd498a8450a2f))

## [1.4.0](https://github.com/woldtwerk-websites/scaffold/compare/v1.3.0...v1.4.0) (2026-11-17)


### Features

* :sparkles: deploy Renovate updates without approval ([d17df82](https://github.com/woldtwerk-websites/scaffold/commit/d17df8297d6b9c09050a721c178bce1a309a17e1))

## [1.3.0](https://github.com/woldtwerk-websites/scaffold/compare/v1.2.0...v1.3.0) (2026-11-04)


### Features

* :sparkles: scaffold the AGENTS.md agent guidance ([f8e7482](https://github.com/woldtwerk-websites/scaffold/commit/f8e7482ec71faf05de39ad5cb31c3cc00f7cfc74))

## [1.2.0](https://github.com/woldtwerk-websites/scaffold/compare/v1.1.0...v1.2.0) (2026-11-03)


### Features

* :sparkles: update drupal skill ([a234d42](https://github.com/woldtwerk-websites/scaffold/commit/a234d42dc627fd699dfd2d61d010e54badebf7fb))

## [1.1.0](https://github.com/woldtwerk-websites/scaffold/compare/v1.0.0...v1.1.0) (2026-11-01)


### Features

* :sparkles: scaffold the deploy hooks, deployer, systemd units, AI skill and private directory ([d1fb85a](https://github.com/woldtwerk-websites/scaffold/commit/d1fb85a3007481ae7214a052563336d2f8d146f0))


### Bug Fixes

* :wrench: drop the misc/scaffold paths, the scaffold now lives in its own package ([239476d](https://github.com/woldtwerk-websites/scaffold/commit/239476d987669969919af0b7ab466a49e431e90d))
