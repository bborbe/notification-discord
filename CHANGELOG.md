# Changelog

All notable changes to this project will be documented in this file.

Please choose versions by [Semantic Versioning](http://semver.org/).

* MAJOR version when you make incompatible API changes,
* MINOR version when you add functionality in a backwards-compatible manner, and
* PATCH version when you make backwards-compatible bug fixes.

## Unreleased

- chore: update github.com/bborbe/collection to v1.21.12, github.com/bborbe/cqrs to v0.6.22, github.com/bborbe/errors to v1.7.5, github.com/bborbe/http to v1.29.4, github.com/bborbe/kafka to v1.31.1, github.com/bborbe/kv to v1.21.35, github.com/bborbe/notification to v0.7.16, github.com/bborbe/run to v1.13.4, github.com/bborbe/sentry to v1.11.5, github.com/bborbe/service to v1.12.6, github.com/bborbe/time to v1.27.33, github.com/bborbe/validation to v1.5.16, github.com/onsi/ginkgo/v2 to v2.41.1, github.com/onsi/gomega to v1.47.7

## v0.2.7

- chore: update Go to 1.27.5 and github.com/bborbe/collection to v1.21.11, github.com/bborbe/errors to v1.7.2, github.com/bborbe/http to v1.29.1, github.com/bborbe/kafka to v1.30.6, github.com/bborbe/kv to v1.21.33, github.com/bborbe/notification to v0.7.14, github.com/bborbe/run to v1.13.1, github.com/bborbe/sentry to v1.11.3, github.com/bborbe/service to v1.12.3, github.com/bborbe/time to v1.27.32, github.com/bborbe/validation to v1.5.14, github.com/onsi/ginkgo/v2 to v2.36.0, github.com/onsi/gomega to v1.45.0

## v0.2.6

- chore: update github.com/bborbe/collection to v1.21.10, github.com/bborbe/cqrs to v0.6.19, github.com/bborbe/http to v1.28.3, github.com/bborbe/kafka to v1.30.5, github.com/bborbe/kv to v1.21.32, github.com/bborbe/time to v1.27.31, github.com/bborbe/validation to v1.5.13, github.com/onsi/ginkgo/v2 to v2.35.0

## v0.2.5

- chore: update github.com/bborbe/collection to v1.21.9, github.com/bborbe/cqrs to v0.6.17, github.com/bborbe/errors to v1.7.1, github.com/bborbe/http to v1.28.0, github.com/bborbe/kv to v1.21.31, github.com/bborbe/notification to v0.7.13, github.com/bborbe/run to v1.13.0, github.com/bborbe/sentry to v1.11.1, github.com/bborbe/service to v1.12.2, github.com/bborbe/time to v1.27.29, github.com/bborbe/validation to v1.5.11

## v0.2.4

- chore: bump `github.com/bborbe/kafka` v1.29.14 → v1.30.3, which classifies a broker network timeout (`i/o timeout`) as a transient broker-unreachable error. A Kafka consumer here previously reported every timed-out consume attempt to Sentry, so a single broker outage produced hundreds of captured events and exhausted the alert-proxy budget meant for real incidents.

## v0.2.3

- chore: remove stale vulnerability ignore IDs that no longer apply
- chore: install Trivy from a pinned sha256-verified release tarball (apt-key is gone from Ubuntu 26.04)

## v0.2.2

- chore: update Go to 1.27.4 and github.com/bborbe/collection to v1.21.7, github.com/bborbe/cqrs to v0.6.16, github.com/bborbe/http to v1.26.34, github.com/bborbe/kafka to v1.29.14, github.com/bborbe/notification to v0.7.12, github.com/bborbe/time to v1.27.28

## v0.2.1

- chore: update github.com/bborbe/http to v1.26.33, github.com/bborbe/kafka to v1.29.13, github.com/bborbe/kv to v1.21.29, github.com/bborbe/notification to v0.7.11, github.com/bborbe/run to v1.11.11, github.com/bborbe/service to v1.11.3, github.com/bborbe/time to v1.27.27, github.com/bborbe/validation to v1.5.9

## v0.2.0

- feat: add a cluster build arm so the image can be built in Kubernetes, not only on the Mac

## v0.1.6

- chore(dark-factory): worktree workflow with PR delivery

## v0.1.5

- chore: update github.com/bborbe/collection to v1.21.6, github.com/bborbe/cqrs to v0.6.15, github.com/bborbe/errors to v1.6.6, github.com/bborbe/http to v1.26.32, github.com/bborbe/kafka to v1.29.11, github.com/bborbe/kv to v1.21.28, github.com/bborbe/notification to v0.7.10, github.com/bborbe/run to v1.11.10, github.com/bborbe/sentry to v1.10.7, github.com/bborbe/service to v1.11.2, github.com/bborbe/time to v1.27.25, github.com/bborbe/validation to v1.5.8, github.com/onsi/ginkgo/v2 to v2.34.0

## v0.1.4
- chore: bump Go toolchain directive to 1.27.3

## v0.1.3

- fix: bump `osv-scanner` to v2.6.0 and `golang.org/x/net` to v0.60.0 so the Linux vulnerability gates stop failing. v2.3.1 pins `golang.org/x/tools` v0.38.0, whose SSA builder aborts with `unexpected expr: *ast.KeyValueExpr` on the promoted-field composite-literal key Go 1.27 permits in the Linux stdlib, so a repo on the old pin passes locally on darwin and fails only in Linux CI. `x/net` v0.58.0 carries `GO-2026-6603/6610/6611/6612/6617`, which fail both `vulncheck` and `trivy`.

## v0.1.2

- fix: rebuild image from post-bump tree (v0.1.1 image was built from pre-bump code)

## v0.1.1

- bump github.com/bborbe/notification to v0.2.0 (adds go-release notification type support)

## v0.1.0

- feat: extract notification discord service from trading monorepo (sends notifications to Discord channels)
