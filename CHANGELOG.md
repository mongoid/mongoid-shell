### 0.5.3 (Next)

* [#35](https://github.com/mongoid/mongoid-shell/pull/35): Pin GitHub Actions to commit SHAs, and have Dependabot update ruby-gem-release and its release workflow in one pull request - [@dblock](https://github.com/dblock).
* [#35](https://github.com/mongoid/mongoid-shell/pull/35): Update danger-pr-comment to 0.4.0 - [@dblock](https://github.com/dblock).
* [#35](https://github.com/mongoid/mongoid-shell/pull/35): Upgrade ruby-gem-release to 0.12.0 - [@dblock](https://github.com/dblock).
* Your contribution here.

### 0.5.2 (2026/11/24)

* [#27](https://github.com/mongoid/mongoid-shell/pull/27): Expand command rendering, error, and entrypoint tests and combine coverage across supported Mongoid versions - [@dblock](https://github.com/dblock).
* [#29](https://github.com/mongoid/mongoid-shell/pull/29): Lint Markdown, YAML, and spelling with rubocop-md, rubocop-prose, rubocop-spellcheck, and rubocop-yaml in a separate Lint workflow, and clean up documentation - [@dblock](https://github.com/dblock).
* [#30](https://github.com/mongoid/mongoid-shell/pull/30): Run tests only on default-branch pushes and pull requests, cancel superseded pull request runs, skip duplicate lint in the test matrix, and bound job times - [@dblock](https://github.com/dblock).
* [#31](https://github.com/mongoid/mongoid-shell/pull/31): Release with ruby-gem-release from a manually dispatched GitHub Actions workflow using RubyGems Trusted Publishing, with dry runs - [@dblock](https://github.com/dblock).
* [#33](https://github.com/mongoid/mongoid-shell/pull/33): Ignore `vendor/bundle` so the release workflow's clean-checkout check passes after `bundler-cache` installs gems - [@dblock](https://github.com/dblock).
* [#34](https://github.com/mongoid/mongoid-shell/pull/34): Upgrade danger-pr-comment to 0.3.0 from the `danger` organization, skip empty Danger report comments, and require current Danger gems - [@dblock](https://github.com/dblock).

### 0.5.1 (2026/10/15)

* [#17](https://github.com/mongoid/mongoid-shell/issues/17): Preserve Extended JSON queries through shell escaping and serialize Hash queries for `mongodump` and `mongoexport` - [@dblock](https://github.com/dblock).

### 0.5.0 (2026/10/14)

* [#25](https://github.com/mongoid/mongoid-shell/pull/25): Add SimpleCov and Coveralls reporting in CI and update status badges - [@dblock](https://github.com/dblock).
* [#24](https://github.com/mongoid/mongoid-shell/pull/24): Test through Ruby 4.0 and MongoDB 8.0 with Mongoid 9, retain legacy coverage, and explicitly bundle OpenStruct - [@dblock](https://github.com/dblock).
* [#20](https://github.com/mongoid/mongoid-shell/pull/20): Added compatibility with Mongoid 7, 8, 9 - [@dblock](https://github.com/dblock).
* Migrated CI from Travis CI to GitHub Actions - [@dblock](https://github.com/dblock).

### 0.4.6 (2017/12/29)

* [#16](https://github.com/mongoid/mongoid-shell/pull/16): Add `--ssl` and `--authenticationDatabase` support to all commands - [@cavvia](https://github.com/cavvia).

### 0.4.5 (2017/09/07)

* [#13](https://github.com/mongoid/mongoid-shell/issues/13): Support masking sensitive values with `to_s(mask_sensitive: true)` - [@dblock](https://github.com/dblock).
* [#14](https://github.com/mongoid/mongoid-shell/pull/14): Refactored arg definitions into `arg` and `option` - [@dblock](https://github.com/dblock).

### 0.4.4 (2017/06/04)

* [#11](https://github.com/mongoid/mongoid-shell/pull/11): Compatibility with Mongoid 6 - [@jbach](https://github.com/jbach).
* [#12](https://github.com/mongoid/mongoid-shell/pull/12): Added Danger, PR linter - [@dblock](https://github.com/dblock).

### 0.4.3 (2016/06/01)

* [#9](https://github.com/mongoid/mongoid-shell/pull/9): Remove example and spec alleging that `--collection` can be specified multiple times - [@joeyAghion](https://github.com/joeyAghion).

### 0.4.2 (2015/02/09)

* [#8](https://github.com/mongoid/mongoid-shell/pull/8): Support repeatable parameters; add `excludeCollection` and `excludeCollectionsWithPrefix` to `mongodump` - [@joeyAghion](https://github.com/joeyAghion).

### 0.4.1 (2015/10/25)

* [#7](https://github.com/mongoid/mongoid-shell/pull/7): Added support for `mongoimport` and `mongoexport` - [@hoang1417](https://github.com/hoang1417).

### 0.4.0 (2015/10/20)

* [#6](https://github.com/mongoid/mongoid-shell/pull/6): Compatibility with Mongoid 5.x - [@dblock](https://github.com/dblock).

### 0.3.0 (2014/07/01)

* [#3](https://github.com/mongoid/mongoid-shell/pull/3): Added Mongoid 4.x support - [@pawelniewie](https://github.com/pawelniewie), [@dblock](https://github.com/dblock).
* [#2](https://github.com/mongoid/mongoid-shell/pull/2): Added support for `--noIndexRestore` to `Mongoid::Shell::Commands::Mongorestore` - [@macreery](https://github.com/macreery).
* [#1](https://github.com/mongoid/mongoid-shell/pull/1): Enforced compatibility with Mongoid 3.x only - [@macreery](https://github.com/macreery).
* Fix: the `mongorestore` command requires a primary node in a replica set - [@dblock](https://github.com/dblock).
* Added Rubocop, Ruby style linter - [@dblock](https://github.com/dblock).
* Upgraded to RSpec 3.x expectation syntax - [@dblock](https://github.com/dblock).

### 0.2.0 (2013/01/29)

* Added `Mongoid::Shell::Commands::Mongo` that generates a command line which connects to the session's primary node - [@dblock](https://github.com/dblock).
* Added `Mongoid::Shell::Commands::Mongostat` that generates a command line for `mongostat` - [@dblock](https://github.com/dblock).
* Added `Mongoid::Shell::Commands::Mongorestore` that generates a command line for `mongorestore` - [@dblock](https://github.com/dblock).
* A `Mongoid::Shell::Errors::SessionNotConnectedError` error will be raised when a session is not connected - [@dblock](https://github.com/dblock).
* Added support for `--out`, `--dbpath`, `--directoryperdb`, `--journal`, `--oplog`, `--repair`, `--forceTableScan`, `--dbpath`, `--ipv6` to `Mongoid::Shell::Commands::Mongodump` - [@dblock](https://github.com/dblock).
* Added support for `--nodb`, `--norc`, `--quiet` and `--ipv6` to `Mongoid::Shell::Commands::Mongo` - [@dblock](https://github.com/dblock).
* It's now possible to override built-in `db`, `username`, `password`, `host` and `primary` - [@dblock](https://github.com/dblock).

### 0.1.0 (2013/01/27)

* Initial public release with support for `mongodump` - [@dblock](https://github.com/dblock).
