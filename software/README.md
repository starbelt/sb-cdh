# CDH Software

Command and data handling (CDH) board software.

**Dependencies**

* A cross-compiler for the CDH micocontroller unit (MCU) (i.e., AArch32
  bare-metal target)
* A library for abstracting the MCU registers (i.e., libopencm3)
* Tools for transferring compiled programs from the host computer to the MCU
  (i.e., stlink tools)

**Setup dependencies**

```bash
# Download the cross-compiler appropriate for your system
# See https://developer.arm.com/downloads/-/arm-gnu-toolchain-downloads

## If your computer is x86_64 Linux:
wget https://developer.arm.com/-/media/Files/downloads/gnu/14.2.rel1/binrel/arm-gnu-toolchain-14.2.rel1-x86_64-arm-none-eabi.tar.xz
tar -xf arm-gnu-toolchain-14.2.rel1-x86_64-arm-none-eabi.tar.xz

# Download the abstraction library
git clone https://github.com/libopencm3/libopencm3.git
cd ../scripts/
source sourcefile.txt
cd ../software/libopencm3/
make

# Install stlink tools
sudo apt install stlink-tools
```

## Quickstart with Blink




