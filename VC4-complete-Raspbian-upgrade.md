These are instructions for a complete replacement of the system's kernel, Mesa, and X Server on Raspbian Jessie (2016-05-27 desktop image) with upstream, for testing the current driver stack.

## First boot

Set your hostname and resize your partition, then:

    sudo apt-get update
    sudo apt-get dist-upgrade

## Building the kernel

    git clone https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git
    cd linux

This will get you git master, which what is trending toward being the next released kernel.  You may also want to test:

    git remote add anholt git@github.com:anholt/linux.git
    git fetch anholt
    git checkout -b drm-vc4-fixes  # The current set of VC4 fixes to be merged to the next kernel release
    git checkout -b drm-vc4-next  # The current set of VC4 changed to be merged to the kernel after the next release.

or

    git remote add next git://git.kernel.org/pub/scm/linux/kernel/git/next/linux-next.git
    git fetch next
    git checkout -b next next/master # All changes to be merged to the kernel after the next relese.

Next, do the build.  Pick one of:

    make bcm2835_defconfig # Raspberry Pi 0/1
    make multi_v7_defconfig # Raspberry Pi 2/3
    make

