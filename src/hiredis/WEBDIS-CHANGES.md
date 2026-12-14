# Webdis changes to Hiredis

Webdis imports Hiredis by including its source code under `src/hiredis`. This document lists the changes made to Hiredis files, mostly made to accommodate the requirements of the Webdis build process.

Webdis currently imports Hiredis version `v1.0.2`: https://github.com/redis/hiredis/commit/b731283245f3183af527237166261ad0768ba7d4.

## Unused code

Unused static functions in `dict.c` are marked with `__attribute__ ((unused))` (via a local `__UNUSED_FUNCTION__` macro) to silence `-Wunused-function` warnings.

## `_POSIX_C_SOURCE`

In `fmacros.h`, the definition of `_POSIX_C_SOURCE` is wrapped in `#ifndef`, so that the value set by the Webdis Makefile (`200809L`) is not overridden.

## Keepalive interval

Added `redisEnableKeepAliveWithInterval(redisContext *c, int interval)` to `hiredis.c` and `hiredis.h`, backported from a later Hiredis version. `redisEnableKeepAlive` now returns the result of `redisKeepAlive` directly.
