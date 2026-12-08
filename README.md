# OpenPLC Runtime version 3

> **⚠️ This project has reached End of Life and is no longer maintained.**
> It has been replaced by [OpenPLC Runtime v4](https://github.com/autonomy-logic/openplc-runtime).
> Please visit the new repository for installation instructions, documentation, and support.

> **Talon Power Systems fork.** This fork carries the Kingsport Engine Plant Line 4 controls
> assets under [`talon/`](talon/README.md): the PW-430 washer program (IEC 61131-3 ST), its
> FDS / IO list / alarm list, a SIL harness and HIL plant model, and the OT security review
> scope. The runtime itself is unmodified upstream OpenPLC v3 (GPLv3).

---

[![Build Status](https://travis-ci.org/thiagoralves/OpenPLC_v3.svg?branch=master)](https://travis-ci.org/thiagoralves/OpenPLC_v3)
[![Build status](https://ci.appveyor.com/api/projects/status/ut3466ixwtyf68qg?svg=true)](https://ci.appveyor.com/project/shrmrf/openplc-v3)

OpenPLC is an open-source [Programmable Logic Controller](https://en.wikipedia.org/wiki/Programmable_logic_controller) that is based on easy to use software. Our focus is to provide a low cost industrial solution for automation and research. OpenPLC has been used in [many research papers](https://scholar.google.com/scholar?as_ylo=2014&q=openplc&hl=en&as_sdt=0,1) as a framework for industrial cyber security research, given that it is the only controller to provide the entire source code.
The OpenPLC Project consists of two sub-projects:
1. [Runtime](https://github.com/thiagoralves/OpenPLC_v3)
2. [Programming editor](https://openplcproject.com/docs/installing-openplc-editor/)


## Installation:
```bash
git clone https://github.com/thiagoralves/OpenPLC_v3.git
cd OpenPLC_v3
./install.sh [platform]
```

Where `[platform]` can be:

`win` - Install OpenPLC on Windows over Cygwin

`linux` - Install OpenPLC on a supported Linux distribution, currently Debian-based, Fedora-based, Opensuse and Alpine Linux is supported.

`docker` - Used by the `Dockerfile` (i.e. doesn't invoke `sudo`)

`rpi` - Install OpenPLC on a Raspberry Pi

`custom` - Skip all specific package installation and tries to install OpenPLC assuming your system already has all dependencies met. This option can be useful if you're trying to install OpenPLC on an unsuported Linux platform or had manually installed all the dependency packages before.

### Building, Installing and Running inside Docker
When using Ubuntu: make sure [`docker for Ubuntu` is installed](https://docs.docker.com/install/linux/docker-ce/ubuntu/)

When using Linux Mint 21: make sure [`docker for Linux Mint 21` is installed](https://computingforgeeks.com/install-docker-docker-compose-on-linux-mint/)

#### Build
```
# instead of running install.sh as stated above, run:
docker build -t openplc:v3 .
```

#### RUN
_Devices can be passed to the `docker` daemon using the `-v` flag (e.g. `-v /dev/ttyACM0:/dev/ttyACM0`)_

```bash
docker run -it --rm --privileged -p 8080:8080 openplc:v3
```

### EtherCAT capability
EtherCAT support comes from the `utils/ethercat_src` git submodule, which links against the [IgH EtherCAT master](https://gitlab.com/etherlab.org/ethercat). `./install.sh linux ethercat` builds `utils/ethercat_src`, but it does not fetch the submodule or build the IgH master, so do these steps first:

1. Fetch the submodules at the revisions this repository pins. A plain `git clone` leaves `utils/ethercat_src` empty, and the install then stops at `[EtherCAT]` with `./install.sh: No such file or directory`:
   ```bash
   git submodule update --init --recursive utils/ethercat_src
   ```
2. Install the build tools and the libxml2 headers (Debian/Ubuntu shown). The installer installs the build tools itself, but only when it runs, after step 3 needs them; it never installs `libxml2-dev`:
   ```bash
   sudo apt-get update
   sudo apt-get install -y build-essential autoconf automake libtool pkg-config cmake libxml2-dev
   ```
3. Build, install and configure the IgH EtherCAT master from `utils/ethercat_src/external/ethercat` (it provides the `ecrt.h` header and `libethercat` the build needs), following the IgH part of the [`ethercat_src` setup instructions at the pinned revision](https://github.com/r2k-in-the-vortex/ethercat_src/blob/f9c636d01327f1800750fcd5917fd81cc23aaa25/README.md#setup-instructions). Skip its `git clone` and `git submodule` commands, since step 1 already fetched the pinned revisions.

Then build OpenPLC with EtherCAT:
```bash
./install.sh linux ethercat
```

The runtime reads `utils/ethercat_src/build/ethercat.cfg`, which the install creates from a default. Before using real hardware, set `xmlfilename` in it to the absolute path of your slave configuration (from `sudo ethercat xml`, for example saved over `utils/ethercat_src/build/master_config.xml`; with a single slave, wrap that output in `<EtherCATInfoList>` ... `</EtherCATInfoList>`, because the runtime only accepts that root element) and set `configonly=0`; the default `configonly=1` only reads the configuration and does not access the device.

The installer exits with status 0 even when the install fails, so check that `install_log.txt` ends with `Compilation finished successfully!`.
