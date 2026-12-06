# Changelog

## 0.2.0 (2026-12-06)


### Bug Fixes

* **kotor-ncs:** keep initialisers when a sub's result feeds an expression ([3952cba](https://github.com/kolto-labs/kotor-formats/commit/3952cba4840d61c673c8853ab74df7ac7d8becd5))

## Changelog

## Unreleased

### Features

* NCS bytecode reader and writer, plus a DeNCS-algorithm decompiler to NSS.
* The decompiler takes its engine-function signatures from a caller-supplied `ActionTable` (`ActionTable::from_nwscript` parses an install's `nwscript.nss`). No engine-function data is compiled in.
