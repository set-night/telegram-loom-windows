# Telegram ClientApp on Windows

The `loom` branch tracks the public Telegram source for this Windows QA workspace. Initial upstream snapshot: `ae569d3b94949cd5f15310dea36ac59441dd2d15`.

## Verified on Windows 11 x64

- Source `b85ad93df0d24e68a12eecc7cb5eceea63a0561a` built in Release. The interactive ClientApp signed in to Telegram Test DC, opened Saved Messages and displayed sent test messages.
- The public build already accepts Telegram API settings at staging time. The live test build reads `TELEGRAM_API_ID` and `TELEGRAM_API_HASH` from its own environment at launch, so those values are not embedded in the EXE. This changes configuration only. The test DC selection, sign-in and UI use the stock code at the source revision.
- Staging used public Telegram-iOS `9dc6a9106a16162e6935e90f8ee39864e4bfd2b1`. The earlier CI recipe rewrites an open-file diagnostic loop in `TimeBasedCleanup.swift` from `while` to `for`. At `b85ad93d` the stock staging script removes the whole diagnostic body for either loop form, so that edit does not affect the compiled Windows client.
- The baseline shows two issues to retest on a newer Windows binary: mouse actions sometimes respond late and the first history viewport can remain blank in an archived sample chat.

## Newer Release candidate

Telegram `daf2230f5bc2dec756b0f9082df825f65210f67a`, public Telegram-iOS `d97259c9d03100d284a1a1fe1da3428795872cfc`, staged Loom `c46cc0d8b602ed2019d4a7eaa8f8ef03751014a9`. Staging completed. On Windows x64, Swift 6.2.3 stopped while compiling `TelegramEngineBackend` for Release in the `LoadableByAddress` pass. The assertion in `LoadableByAddress.cpp:2199` was `Source and target type do not match`. Packaging and smoke did not complete.

Primary checks after a successful package build are clean ZIP launch, input responsiveness, chat history on first open and scroll, Saved Messages, settings, drafts after restart and media playback.
