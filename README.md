# Unreal toolkit

Blueprint-friendly C++ helpers for Unreal Engine 5, packaged as a small
plugin you can drop into any project.

## Install

**As a project plugin** — copy or symlink this folder into
`<YourProject>/Plugins/DvToolkit`, then regenerate project files.

**As an engine plugin** — place it in
`<UE_5.5>/Engine/Plugins/Marketplace/DvToolkit`.

Then enable it in the Plugins browser under *Utility*.

## Requirements

- Unreal Engine 5.5
- Visual Studio 2022 (or the platform toolchain Unreal expects)

## Status

Module skeleton is in place and compiles against UE 5.5. Functions are added
one at a time, each with a test — see [devbot](https://github.com/AumSohoni/devbot).

## Licence

MIT
