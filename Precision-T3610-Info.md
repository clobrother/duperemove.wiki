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
    apicid		: 0
    initial apicid	: 0
    fpu		: yes
    fpu_exception	: yes
    cpuid level	: 13
    wp		: yes
    flags		: fpu vme de pse tsc msr pae mce cx8 apic sep mtrr pge mca cmov pat pse36 clflush dts acpi mmx fxsr sse sse2 ss ht tm pbe syscall nx pdpe1gb rdtscp lm constant_tsc arch_perfmon pebs bts rep_good nopl xtopology nonstop_tsc aperfmperf eagerfpu pni pclmulqdq dtes64 monitor ds_cpl vmx smx est tm2 ssse3 cx16 xtpr pdcm pcid dca sse4_1 sse4_2 x2apic popcnt tsc_deadline_timer aes xsave avx f16c rdrand lahf_lm ida arat epb pln pts dtherm tpr_shadow vnmi flexpriority ept vpid fsgsbase smep erms xsaveopt
bugs		:
    bogomips	: 7381.82
    clflush size	: 64
    cache_alignment	: 64
    address sizes	: 46 bits physical, 48 bits virtual
    power management:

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

## Disk (Samsung 840 Series SSD revision BB6Q) ~760 Gigabytes user data (copy of /home from my workstation)

    weyoun2:~ # btrfs fi df /btrfs/
    Data, single: total=766.01GiB, used=760.24GiB
    System, single: total=4.00MiB, used=88.00KiB
    Metadata, single: total=4.01GiB, used=2.52GiB
    unknown, single: total=512.00MiB, used=0.00
