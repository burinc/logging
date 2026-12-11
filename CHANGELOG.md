# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.0.3] - 2026-11-14

Exclude clojure.core/name from clojure.tools.logging.impl, so loading it no longer warns.

## [0.0.2] - 2026-07-29

### Fixed

- `write!` to stderr appends the newline, so consecutive log lines no longer run together on one line.

## [0.0.1] - 2026-06-23

First tagged release. Reference as a jolt git dependency via deps.edn with :git/url and this commit's SHA.
