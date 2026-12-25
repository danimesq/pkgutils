# Redox ARMv7 porting notes

This note tracks the work needed to include `pkgutils` in the Redox ARMv7-A
userspace effort. The initial hardware target is the Allwinner H3 / Cortex-A7
Orange Pi One, with QEMU-based bring-up used before physical-board validation.

## Project scope

`pkgutils` provides the Redox package-management command-line utility and
related package client functionality. Its presence in a source tree does not,
by itself, mean that ARMv7 packages are available from a package repository.

## ARMv7 validation checklist

- Build the package-management binaries and libraries for the Redox AArch32
  target selected by the build system.
- Ensure target selection resolves the ARMv7 package repository, rather than
  falling back to an x86_64 repository.
- Publish and verify ARMv7 package metadata and archives, including signature
  verification with the normal Redox package trust configuration.
- Exercise package search, information queries, installation, removal, update,
  and installed-package listing against an ARMv7 image.
- Verify the same workflow in QEMU before testing it on an Orange Pi One.

## Status

**Not yet validated for Redox ARMv7.** This is a porting checklist, not a claim
that ARMv7 packages or a complete ARMv7 package repository are already
available.
