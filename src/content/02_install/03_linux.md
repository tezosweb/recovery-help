---
title: Linux installation
description: How to install John the Ripper and its dependencies on Linux.
menu: Linux
date: 2026-12-01
---

You can install John the Ripper using [Flatpak](#john-the-ripper-flatpak-installation) or a [local build](#john-the-ripper-build-installation) on most Linux Operating Systems. The following instructions are for Ubuntu and similar Debian-based distributions. [Fedora instructions are available in the John the Ripper repository](https://github.com/openwall/john/blob/bleeding-jumbo/doc/INSTALL-FEDORA).


## Install GPU and OpenCL drivers

Before installing John the Ripper, check whether you have a [supported Linux graphics card](https://opencl.gpuinfo.org/listdevices.php?platform=linux).

If you have a supported **NVIDIA GPU**, install the OpenCL drivers with:

{{ terminal }}
```bash
sudo apt-get -y install nvidia-opencl-dev
```

If you have a supported **AMD GPU**, [download and install the drivers from the AMD website](https://www.amd.com/en/support/download/linux-drivers.html) (further [installation instructions are available](https://amdgpu-install.readthedocs.io/en/latest/)). Then install the OpenCL drivers with:

{{ terminal }}
```bash
sudo apt-get -y install ocl-icd-opencl-dev opencl-headers
```


## John the Ripper Flatpak installation

Most Linux distributions support Flatpak. To install John the Ripper:

{{ terminal }}
```bash
sudo apt update
sudo apt install flatpak -y
flatpak remote-add --if-not-exists flathub https://dl.flathub.org/repo/flathub.flatpakrepo
flatpak install flathub com.openwall.John
```

Test the installation:

{{ terminal }}
```bash
flatpak run com.openwall.John --list=build-info
```

For the purposes of this tutorial, we presume you can run `john` from any directory without using `flatpak run`. Add the following line to the end of your `~/.bashrc` (or similar) shell configuration file:

{{ .bashrc }}
```bash
alias john='flatpak run com.openwall.John'
```

Save the file, restart your terminal, then test with:

{{ terminal }}
```bash
john --list=build-info
```


## John the Ripper build installation

Compiling John the Ripper on your local system may provide better performance. Install it with:

{{ terminal }}
```bash
# install dependencies
sudo apt update
sudo apt-get -y install git build-essential libssl-dev zlib1g-dev install pkg-config libgmp-dev libpcap-dev libbz2-dev

# clone bleeding-jumbo repository
mkdir -p ~/src
cd ~/src
git clone https://github.com/openwall/john -b bleeding-jumbo john

## build
cd ~/src/john/src
./configure && make -s clean && make -sj4
```

Test the installation:

{{ terminal }}
```bash
cd ~/src/john/run
./john --list=build-info
```

The `~/src/john/run` directory contains John the Ripper executables. You can run `john` from the terminal using the full path, e.g.

{{ terminal }}
```bash
~/src/john/run/john
```

For the purposes of this tutorial, we presume you can run `john` from any directory without using the full path. You can temporarily update your Linux `PATH` environment variable for the current terminal session using the command:

{{ terminal }}
```bash
# temporary PATH update: run after opening terminal
PATH=$PATH:$HOME/src/john/run
```

Or you can permanently update your Linux `PATH` environment variable if you intend running John the Ripper regularly by adding the following line to the bottom of your `~/.bashrc` (or similar) shell configuration file, e.g.

{{ `.bashrc` }}
```bash
# add John the Ripper
export PATH=$PATH:$HOME/src/john/run
```

Close and restart your terminal then test you can run `john` from any directory:

{{ terminal }}
```bash
cd ~
john --list=build-info
```


## GPU support

Check whether John the Ripper can access your GPUs:

{{ terminal }}
```bash
john --list=opencl-devices
```

You will either see a list of devices or an error such as *"Error: No OpenCL-capable devices were detected"*. Test GPU performance by entering:

{{ terminal }}
```bash
john --test --format=tezos-opencl
```

<a href="__/create-hash/" class="button">Create your Tezos password `hash.txt` file...</a>
