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
EtherCAT support comes from the `utils/ethercat_src` git submodule, which links against the [IgH EtherCAT master](https://gitlab.com/etherlab.org/ethercat). The installer does not fetch or build either of them, so do these steps before running it:

1. Fetch the submodules. A plain `git clone` leaves `utils/ethercat_src` empty, and the install then stops at `[EtherCAT]` with `./install.sh: No such file or directory` and `OpenPLC was NOT installed!`:
   ```bash
   git submodule update --init --recursive utils/ethercat_src
   ```
2. Install the libxml2 headers (`sudo apt-get install libxml2-dev` on Debian/Ubuntu); `./install.sh linux` does not install them.
3. Build and install the IgH EtherCAT master from `utils/ethercat_src/external/ethercat` (it provides the `ecrt.h` header and `libethercat` the build needs) and configure it for your network adapter, as described in [`utils/ethercat_src/README.md`](https://github.com/r2k-in-the-vortex/ethercat_src#setup-instructions).

Then build OpenPLC with EtherCAT:
```bash
./install.sh linux ethercat
```

The EtherCAT options are in `utils/ethercat_src/build/ethercat.cfg`, next to the slave configuration `master_config.xml`. If a step fails, the installer prints `OpenPLC was NOT installed!` but still exits with status 0, so check the end of `install_log.txt`.
