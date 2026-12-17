# Signaloid SoC application
This directory holds the application that runs on the Signaloid C0-microSD.

## Anonymized LLVM IR

The build can also write an anonymized copy of the combined LLVM IR of the
application, with symbols renamed and debug information removed, to
`main-anon-final.ll`. It is off by default. To turn it on, set
`SIGNALOID_ANONYMIZE` to `on`, `1`, `yes` or `true` (any letter case) in
`config.mk`, or pass it to `make`:

```makefile
SIGNALOID_ANONYMIZE = on
```

If the anonymized IR cannot be produced, the build prints a `[WARNING]` line
and keeps its own exit code. If the build fails before `main-link.ll` is up to
date, no anonymized IR is produced.

## How to flash
1. Modify the `TOOLKIT` flag in the `Makefile` to point to your C0-microSD toolkit, and the `DEVICE` flag to point to your C0-microSD device path.
2. Run `make` to build the application.
3. Run `make flash` and `make switch` (the green LED should blink). Both targets use `sudo`.
4. Power cycle the C0-microSD (the green LED should light up).
