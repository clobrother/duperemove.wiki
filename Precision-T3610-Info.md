## Kernel/Distribution

    weyoun2:~ # cat /etc/SuSE-release
    openSUSE 13.1 (x86_64)
    VERSION = 13.1
    CODENAME = Bottle

    weyoun2:~ # uname -a
    Linux weyoun2 3.17.0-rc7 #52 SMP Mon Sep 29 22:36:10 PDT 2014 x86_64 x86_64 x86_64 GNU/Linux


## CPU (8 x 3.70GHz Intel Xeon E5-1620)

    weyoun2:~ # cat /proc/cpuinfo
    processor	: 0
    vendor_id	: GenuineIntel
    cpu family	: 6
    model		: 62
    model name	: Intel(R) Xeon(R) CPU E5-1620 v2 @ 3.70GHz
    stepping	: 4
    microcode	: 0x416
    cpu MHz		: 1200.042
    cache size	: 10240 KB
    physical id	: 0
    siblings	: 8
    core id		: 0
    cpu cores	: 4

    <8 cpus in total, redudant info removed>

## Memory (16GB RAM)

    weyoun2:~ # cat /proc/meminfo | head -10
    MemTotal:       16409404 kB
    MemFree:         2073728 kB
    MemAvailable:   15942148 kB
    Buffers:           32432 kB
    Cached:         13649272 kB
    SwapCached:            0 kB
    Active:          4309860 kB
    Inactive:        9403728 kB
    Active(anon):        668 kB
    Inactive(anon):    37112 kB

## Disk (Samsung 840 Series SSD revision BB6Q) ~760 Gigabytes data on a seperate partition

    weyoun2:~ # btrfs fi df /btrfs/
    Data, single: total=766.01GiB, used=760.24GiB
    System, single: total=4.00MiB, used=88.00KiB
    Metadata, single: total=4.01GiB, used=2.52GiB
    unknown, single: total=512.00MiB, used=0.00
