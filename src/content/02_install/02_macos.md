---
title: macOS installation
description: How to install John the Ripper and its dependencies on macOS.
menu: macOS
date: 2026-12-08
---

Precompiled versions of John the Ripper are [available for macOS](https://github.com/openwall/john-packages/releases/latest).

<youtube-lite video="Jy0S3zIOp7E"></youtube-lite>

If you do not have it already, [install Homebrew](https://brew.sh/) from the command line:

```bash
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```

Then install John the Ripper:

```bash
brew install john-jumbo
```

Test you can run `john` from any directory:

{{ terminal }}
```bash
john --list=build-info
```


## GPU support

John the Ripper communicates with your graphics card using OpenCL (Open Computing Language). Apple M chips support OpenCL so there should be nothing to install or configure.

Check whether John the Ripper can access your GPUs:

{{ terminal }}
```bash
john --list=opencl-devices
```

You will either see a list of devices or an error such as *"No OpenCL-capable devices were detected"*. Test GPU performance by entering:

{{ terminal }}
```bash
john --test --format=tezos-opencl
```

<a href="__/create-hash/" class="button">Create your Tezos password `hash.txt` file...</a>
