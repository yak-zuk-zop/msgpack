# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [0.10.0] - 2026-12-14

### Improved
- refined decoding an incomplete binary of nested msgpack types (arrays and maps) without rollback when only the last element is missing
- copied binary on raw & string decoding
- replaced msgpack naive unpacker with all-purpose one
- optimized string packing: removed extra `unicode:characters_to_list/1` call
- renamed unclear parse error `not_just_binary` to `trailing_data`
- used binary pattern `<<_, _/binary>>` instead of guard in case
- removed `{cover_enabled, true}` - it slows down tests and makes benchmark measures worse
- tightened compiler warnings in rebar.config
### Fixed
- float decoding in `msgpack_decoder` module: 64-bit NaN floats were decoded as 32-bit with a 4-byte tail
### Added
- spec annotations to test modules
### Misc
- made it possible to run test module isolated via
```shell
make test.TEST_NAME
```
- added doc folder to gitignore

## [0.9.0] - 2026-10-06

### Added
Initial version that supports:
- most MessagePack types
- simple pack/unpack
- stream decoding of chunked binary

[0.10.0]: https://github.com/yak-zuk-zop/msgpack/compare/v0.9.0...v0.10.0
[0.9.0]: https://github.com/yak-zuk-zop/msgpack/releases/tag/v0.9.0
