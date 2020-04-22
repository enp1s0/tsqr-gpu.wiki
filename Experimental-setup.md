```
MAIL=/var/mail/USER
USER=USER
SSH_CLIENT=192.168.205.11 54710 22
LC_TIME=ja_JP.UTF-8
SHLVL=1
HOME=/home/USER
OLDPWD=/home/USER
SSH_TTY=/dev/pts/0
MODULES_CMD=/usr/lib/x86_64-linux-gnu/modulecmd.tcl
LC_MONETARY=ja_JP.UTF-8
ENV=/usr/share/modules/init/profile.sh
DBUS_SESSION_BUS_ADDRESS=unix:path=/run/USER/1000/bus
LOGNAME=USER
_=./collect_environment.sh
XDG_SESSION_ID=1369
TERM=xterm
PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/games:/usr/local/games:/snap/bin
LC_ADDRESS=ja_JP.UTF-8
XDG_RUNTIME_DIR=/run/USER/1000
LANG=en_US.UTF-8
LC_TELEPHONE=ja_JP.UTF-8
LC_NAME=ja_JP.UTF-8
SHELL=/bin/bash
LC_MEASUREMENT=ja_JP.UTF-8
LC_IDENTIFICATION=ja_JP.UTF-8
BASH_ENV=/usr/share/modules/init/bash
LC_ALL=en_US.UTF-8
PWD=/home/USER/Author-Kit
LOADEDMODULES=
SSH_CONNECTION=192.168.205.11 54710 192.168.205.41 22
XDG_DATA_DIRS=/usr/local/share:/usr/share:/var/lib/snapd/desktop
LC_NUMERIC=ja_JP.UTF-8
LC_PAPER=ja_JP.UTF-8
MODULEPATH=/home/USER/modulefiles
MODULESHOME=/usr/share/modules
+ lsb_release -a
No LSB modules are available.
Distributor ID: Ubuntu
Description:    Ubuntu 18.04.4 LTS
Release:        18.04
Codename:       bionic
+ uname -a
Linux teslav 4.15.0-91-generic #92-Ubuntu SMP Fri Feb 28 11:09:48 UTC 2020 x86_64 x86_64 x86_64 GNU/Linux
+ lscpu
Architecture:        x86_64
CPU op-mode(s):      32-bit, 64-bit
Byte Order:          Little Endian
CPU(s):              32
On-line CPU(s) list: 0-31
Thread(s) per core:  2
Core(s) per socket:  8
Socket(s):           2
NUMA node(s):        2
Vendor ID:           GenuineIntel
CPU family:          6
Model:               63
Model name:          Intel(R) Xeon(R) CPU E5-2630 v3 @ 2.40GHz
Stepping:            2
CPU MHz:             1200.787
CPU max MHz:         3200.0000
CPU min MHz:         1200.0000
BogoMIPS:            4799.84
Virtualization:      VT-x
L1d cache:           32K
L1i cache:           32K
L2 cache:            256K
L3 cache:            20480K
NUMA node0 CPU(s):   0-7,16-23
NUMA node1 CPU(s):   8-15,24-31
Flags:               fpu vme de pse tsc msr pae mce cx8 apic sep mtrr pge mca cmov pat pse36 clflush dts acpi mmx fxsr sse sse2 ss ht tm pbe syscall nx pdpe1gb rdtscp lm constant_tsc arch_perfmon pebs bts rep_good nopl xtopology nonstop_tsc cpuid aperfmperf pni pclmulqdq dtes64 monitor ds_cpl vmx smx est tm2 ssse3 sdbg fma cx16 xtpr pdcm pcid dca sse4_1 sse4_2 x2apic movbe popcnt tsc_deadline_timer aes xsave avx f16c rdrand lahf_lm abm cpuid_fault epb invpcid_single pti intel_ppin ssbd ibrs ibpb stibp tpr_shadow vnmi flexpriority ept vpid fsgsbase tsc_adjust bmi1 avx2 smep bmi2 erms invpcid cqm xsaveopt cqm_llc cqm_occup_llc dtherm ida arat pln pts md_clear flush_l1d
+ cat /proc/meminfo
MemTotal:       65842748 kB
MemFree:        56519528 kB
MemAvailable:   64472736 kB
Buffers:          146708 kB
Cached:          7997376 kB
SwapCached:        12408 kB
Active:          2616428 kB
Inactive:        5607332 kB
Active(anon):      53540 kB
Inactive(anon):    23152 kB
Active(file):    2562888 kB
Inactive(file):  5584180 kB
Unevictable:           4 kB
Mlocked:               4 kB
SwapTotal:       2097148 kB
SwapFree:        2002680 kB
Dirty:               672 kB
Writeback:             0 kB
AnonPages:         73128 kB
Mapped:            64984 kB
Shmem:               392 kB
Slab:             762140 kB
SReclaimable:     471844 kB
SUnreclaim:       290296 kB
KernelStack:       10848 kB
PageTables:         8816 kB
NFS_Unstable:          0 kB
Bounce:                0 kB
WritebackTmp:          0 kB
CommitLimit:    35018520 kB
Committed_AS:    2463912 kB
VmallocTotal:   34359738367 kB
VmallocUsed:           0 kB
VmallocChunk:          0 kB
HardwareCorrupted:     0 kB
AnonHugePages:         0 kB
ShmemHugePages:        0 kB
ShmemPmdMapped:        0 kB
CmaTotal:              0 kB
CmaFree:               0 kB
HugePages_Total:       0
HugePages_Free:        0
HugePages_Rsvd:        0
HugePages_Surp:        0
Hugepagesize:       2048 kB
DirectMap4k:     1795368 kB
DirectMap2M:    65191936 kB
DirectMap1G:     2097152 kB
+ inxi -F -c0
./collect_environment.sh: 14: ./collect_environment.sh: inxi: not found
+ lsblk -a
NAME   MAJ:MIN RM   SIZE RO TYPE MOUNTPOINT
loop0    7:0    0  54.7M  1 loop /snap/core18/1668
loop1    7:1    0 140.7M  1 loop /snap/gnome-3-26-1604/97
loop2    7:2    0  91.4M  1 loop /snap/core/8689
loop3    7:3    0   956K  1 loop /snap/gnome-logs/93
loop4    7:4    0  14.8M  1 loop /snap/gnome-characters/495
loop5    7:5    0   3.7M  1 loop /snap/gnome-system-monitor/127
loop6    7:6    0   4.3M  1 loop /snap/gnome-calculator/704
loop7    7:7    0    55M  1 loop /snap/core18/1705
loop8    7:8    0   3.7M  1 loop /snap/gnome-system-monitor/135
loop9    7:9    0 156.7M  1 loop /snap/gnome-3-28-1804/110
loop10   7:10   0 160.2M  1 loop /snap/gnome-3-28-1804/116
loop11   7:11   0 140.7M  1 loop /snap/gnome-3-26-1604/98
loop12   7:12   0   956K  1 loop /snap/gnome-logs/81
loop13   7:13   0         1 loop
loop14   7:14   0  48.3M  1 loop /snap/gtk-common-themes/1474
loop15   7:15   0   4.2M  1 loop /snap/gnome-calculator/544
loop16   7:16   0  14.8M  1 loop /snap/gnome-characters/399
loop17   7:17   0  54.8M  1 loop /snap/gtk-common-themes/1502
loop18   7:18   0  93.8M  1 loop /snap/core/8935
loop19   7:19   0         0 loop
sda      8:0    0   1.8T  0 disk
├─sda1   8:1    0   512M  0 part /boot/efi
└─sda2   8:2    0   1.8T  0 part /
+ lsscsi -s
./collect_environment.sh: 16: ./collect_environment.sh: lsscsi: not found
+ module list
./collect_environment.sh: 17: ./collect_environment.sh: module: not found
+ nvidia-smi
Tue Apr 21 20:40:03 2020
+-----------------------------------------------------------------------------+
| NVIDIA-SMI 418.87.00    Driver Version: 418.87.00    CUDA Version: 10.1     |
|-------------------------------+----------------------+----------------------+
| GPU  Name        Persistence-M| Bus-Id        Disp.A | Volatile Uncorr. ECC |
| Fan  Temp  Perf  Pwr:Usage/Cap|         Memory-Usage | GPU-Util  Compute M. |
|===============================+======================+======================|
|   0  Tesla V100-PCIE...  Off  | 00000000:02:00.0 Off |                    0 |
| N/A   31C    P0    35W / 250W |      0MiB / 16130MiB |      0%      Default |
+-------------------------------+----------------------+----------------------+

+-----------------------------------------------------------------------------+
| Processes:                                                       GPU Memory |
|  GPU       PID   Type   Process name                             Usage      |
|=============================================================================|
|  No running processes found                                                 |
+-----------------------------------------------------------------------------+
+ lshw -short -quiet -sanitize
+ cat
WARNING: you should run this program as super-user.
H/W path         Device   Class          Description
====================================================
                          system         Computer
/0                        bus            Motherboard
/0/1                      memory         62GiB System memory
/0/2                      processor      Intel(R) Xeon(R) CPU E5-2630 v3 @ 2.40GHz
/0/3                      processor      Intel(R) Xeon(R) CPU E5-2630 v3 @ 2.40GHz
/0/100                    bridge         Xeon E7 v3/Xeon E5 v3/Core i7 DMI2
/0/100/1                  bridge         Xeon E7 v3/Xeon E5 v3/Core i7 PCI Express Root Port 1
/0/100/2                  bridge         Xeon E7 v3/Xeon E5 v3/Core i7 PCI Express Root Port 2
/0/100/2/0                display        GV100GL [Tesla V100 PCIe 16GB]
/0/100/3                  bridge         Xeon E7 v3/Xeon E5 v3/Core i7 PCI Express Root Port 3
/0/100/4                  generic        Xeon E7 v3/Xeon E5 v3/Core i7 DMA Channel 0
/0/100/4.1                generic        Xeon E7 v3/Xeon E5 v3/Core i7 DMA Channel 1
/0/100/4.2                generic        Xeon E7 v3/Xeon E5 v3/Core i7 DMA Channel 2
/0/100/4.3                generic        Xeon E7 v3/Xeon E5 v3/Core i7 DMA Channel 3
/0/100/4.4                generic        Xeon E7 v3/Xeon E5 v3/Core i7 DMA Channel 4
/0/100/4.5                generic        Xeon E7 v3/Xeon E5 v3/Core i7 DMA Channel 5
/0/100/4.6                generic        Xeon E7 v3/Xeon E5 v3/Core i7 DMA Channel 6
/0/100/4.7                generic        Xeon E7 v3/Xeon E5 v3/Core i7 DMA Channel 7
/0/100/5                  generic        Xeon E7 v3/Xeon E5 v3/Core i7 Address Map, VTd_Misc, System Management
/0/100/5.1                generic        Xeon E7 v3/Xeon E5 v3/Core i7 Hot Plug
/0/100/5.2                generic        Xeon E7 v3/Xeon E5 v3/Core i7 RAS, Control Status and Global Errors
/0/100/5.4                generic        Xeon E7 v3/Xeon E5 v3/Core i7 I/O APIC
/0/100/11                 generic        C610/X99 series chipset SPSR
/0/100/11.4               storage        C610/X99 series chipset sSATA Controller [AHCI mode]
/0/100/14                 bus            C610/X99 series chipset USB xHCI Host Controller
/0/100/16                 communication  C610/X99 series chipset MEI Controller #1
/0/100/16.1               communication  C610/X99 series chipset MEI Controller #2
/0/100/1a                 bus            C610/X99 series chipset USB Enhanced Host Controller #2
/0/100/1b                 multimedia     C610/X99 series chipset HD Audio Controller
/0/100/1c                 bridge         C610/X99 series chipset PCI Express Root Port #1
/0/100/1c.3               bridge         C610/X99 series chipset PCI Express Root Port #4
/0/100/1c.3/0             bridge         AST1150 PCI-to-PCI Bridge
/0/100/1c.3/0/0           display        ASPEED Graphics Family
/0/100/1c.4               bridge         C610/X99 series chipset PCI Express Root Port #5
/0/100/1c.4/0    ens4     network        AQC107 NBase-T/IEEE 802.3bz Ethernet Controller [AQtion]
/0/100/1d                 bus            C610/X99 series chipset USB Enhanced Host Controller #1
/0/100/1f                 bridge         C610/X99 series chipset LPC Controller
/0/100/1f.2               storage        C610/X99 series chipset 6-Port SATA Controller [AHCI mode]
/0/100/1f.3               bus            C610/X99 series chipset SMBus Controller
/0/6                      generic        Xeon E7 v3/Xeon E5 v3/Core i7 QPI Link 0
/0/7                      generic        Xeon E7 v3/Xeon E5 v3/Core i7 QPI Link 0
/0/8                      generic        Xeon E7 v3/Xeon E5 v3/Core i7 QPI Link 0
/0/9                      generic        Xeon E7 v3/Xeon E5 v3/Core i7 QPI Link 1
/0/a                      generic        Xeon E7 v3/Xeon E5 v3/Core i7 QPI Link 1
/0/b                      generic        Xeon E7 v3/Xeon E5 v3/Core i7 QPI Link 1
/0/c                      generic        Xeon E7 v3/Xeon E5 v3/Core i7 R3 QPI Link 0 & 1 Monitoring
/0/d                      generic        Xeon E7 v3/Xeon E5 v3/Core i7 R3 QPI Link 0 & 1 Monitoring
/0/e                      generic        Xeon E7 v3/Xeon E5 v3/Core i7 R3 QPI Link 0 & 1 Monitoring
/0/f                      generic        Xeon E7 v3/Xeon E5 v3/Core i7 Unicast Registers
/0/10                     generic        Xeon E7 v3/Xeon E5 v3/Core i7 Unicast Registers
/0/11                     generic        Xeon E7 v3/Xeon E5 v3/Core i7 Unicast Registers
/0/12                     generic        Xeon E7 v3/Xeon E5 v3/Core i7 Unicast Registers
/0/13                     generic        Xeon E7 v3/Xeon E5 v3/Core i7 Unicast Registers
/0/14                     generic        Xeon E7 v3/Xeon E5 v3/Core i7 Unicast Registers
/0/15                     generic        Xeon E7 v3/Xeon E5 v3/Core i7 Unicast Registers
/0/16                     generic        Xeon E7 v3/Xeon E5 v3/Core i7 Unicast Registers
/0/17                     generic        Xeon E7 v3/Xeon E5 v3/Core i7 Buffered Ring Agent
/0/18                     generic        Xeon E7 v3/Xeon E5 v3/Core i7 Buffered Ring Agent
/0/19                     generic        Xeon E7 v3/Xeon E5 v3/Core i7 System Address Decoder & Broadcast Registers
/0/1a                     generic        Xeon E7 v3/Xeon E5 v3/Core i7 System Address Decoder & Broadcast Registers
/0/1b                     generic        Xeon E7 v3/Xeon E5 v3/Core i7 System Address Decoder & Broadcast Registers
/0/1c                     generic        Xeon E7 v3/Xeon E5 v3/Core i7 PCIe Ring Interface
/0/1d                     generic        Xeon E7 v3/Xeon E5 v3/Core i7 PCIe Ring Interface
/0/1e                     generic        Xeon E7 v3/Xeon E5 v3/Core i7 Scratchpad & Semaphore Registers
/0/1f                     generic        Xeon E7 v3/Xeon E5 v3/Core i7 Scratchpad & Semaphore Registers
/0/20                     generic        Xeon E7 v3/Xeon E5 v3/Core i7 Scratchpad & Semaphore Registers
/0/21                     generic        Xeon E7 v3/Xeon E5 v3/Core i7 Home Agent 0
/0/22                     generic        Xeon E7 v3/Xeon E5 v3/Core i7 Home Agent 0
/0/23                     generic        Xeon E7 v3/Xeon E5 v3/Core i7 Integrated Memory Controller 0 Target Address, Thermal & RAS Registers
/0/24                     generic        Xeon E7 v3/Xeon E5 v3/Core i7 Integrated Memory Controller 0 Target Address, Thermal & RAS Registers
/0/25                     generic        Xeon E7 v3/Xeon E5 v3/Core i7 Integrated Memory Controller 0 Channel Target Address Decoder
/0/26                     generic        Xeon E7 v3/Xeon E5 v3/Core i7 Integrated Memory Controller 0 Channel Target Address Decoder
/0/27                     generic        Xeon E7 v3/Xeon E5 v3/Core i7 Integrated Memory Controller 0 Channel Target Address Decoder
/0/28                     generic        Xeon E7 v3/Xeon E5 v3/Core i7 Integrated Memory Controller 0 Channel Target Address Decoder
/0/29                     generic        Xeon E7 v3/Xeon E5 v3/Core i7 DDRIO Channel 0/1 Broadcast
/0/2a                     generic        Xeon E7 v3/Xeon E5 v3/Core i7 DDRIO Global Broadcast
/0/2b                     generic        Xeon E7 v3/Xeon E5 v3/Core i7 Integrated Memory Controller 0 Channel 0 Thermal Control
/0/2c                     generic        Xeon E7 v3/Xeon E5 v3/Core i7 Integrated Memory Controller 0 Channel 1 Thermal Control
/0/2d                     generic        Xeon E7 v3/Xeon E5 v3/Core i7 Integrated Memory Controller 0 Channel 0 ERROR Registers
/0/2e                     generic        Xeon E7 v3/Xeon E5 v3/Core i7 Integrated Memory Controller 0 Channel 1 ERROR Registers
/0/2f                     generic        Xeon E7 v3/Xeon E5 v3/Core i7 DDRIO (VMSE) 0 & 1
/0/30                     generic        Xeon E7 v3/Xeon E5 v3/Core i7 DDRIO (VMSE) 0 & 1
/0/31                     generic        Xeon E7 v3/Xeon E5 v3/Core i7 DDRIO (VMSE) 0 & 1
/0/32                     generic        Xeon E7 v3/Xeon E5 v3/Core i7 DDRIO (VMSE) 0 & 1
/0/33                     generic        Xeon E7 v3/Xeon E5 v3/Core i7 Integrated Memory Controller 0 Channel 2 Thermal Control
/0/34                     generic        Xeon E7 v3/Xeon E5 v3/Core i7 Integrated Memory Controller 0 Channel 3 Thermal Control
/0/35                     generic        Xeon E7 v3/Xeon E5 v3/Core i7 Integrated Memory Controller 0 Channel 2 ERROR Registers
/0/36                     generic        Xeon E7 v3/Xeon E5 v3/Core i7 Integrated Memory Controller 0 Channel 3 ERROR Registers
/0/37                     generic        Xeon E7 v3/Xeon E5 v3/Core i7 Integrated Memory Controller 1 Target Address, Thermal & RAS Registers
/0/38                     generic        Xeon E7 v3/Xeon E5 v3/Core i7 DDRIO Channel 2/3 Broadcast
/0/39                     generic        Xeon E7 v3/Xeon E5 v3/Core i7 DDRIO Global Broadcast
/0/3a                     generic        Xeon E7 v3/Xeon E5 v3/Core i7 Integrated Memory Controller 1 Channel 0 Thermal Control
/0/3b                     generic        Xeon E7 v3/Xeon E5 v3/Core i7 DDRIO (VMSE) 2 & 3
/0/3c                     generic        Xeon E7 v3/Xeon E5 v3/Core i7 DDRIO (VMSE) 2 & 3
/0/3d                     generic        Xeon E7 v3/Xeon E5 v3/Core i7 DDRIO (VMSE) 2 & 3
/0/3e                     generic        Xeon E7 v3/Xeon E5 v3/Core i7 DDRIO (VMSE) 2 & 3
/0/3f                     generic        Xeon E7 v3/Xeon E5 v3/Core i7 Power Control Unit
/0/40                     generic        Xeon E7 v3/Xeon E5 v3/Core i7 Power Control Unit
/0/41                     generic        Xeon E7 v3/Xeon E5 v3/Core i7 Power Control Unit
/0/42                     generic        Xeon E7 v3/Xeon E5 v3/Core i7 Power Control Unit
/0/43                     generic        Xeon E7 v3/Xeon E5 v3/Core i7 Power Control Unit
/0/44                     generic        Xeon E7 v3/Xeon E5 v3/Core i7 VCU
/0/45                     generic        Xeon E7 v3/Xeon E5 v3/Core i7 VCU
/0/0                      bridge         Xeon E7 v3/Xeon E5 v3/Core i7 PCI Express Root Port 0
/0/0/0           eno1     network        I350 Gigabit Network Connection
/0/0/0.1         eno2     network        I350 Gigabit Network Connection
/0/4                      generic        Xeon E7 v3/Xeon E5 v3/Core i7 DMA Channel 0
/0/4.1                    generic        Xeon E7 v3/Xeon E5 v3/Core i7 DMA Channel 1
/0/4.2                    generic        Xeon E7 v3/Xeon E5 v3/Core i7 DMA Channel 2
/0/4.3                    generic        Xeon E7 v3/Xeon E5 v3/Core i7 DMA Channel 3
/0/4.4                    generic        Xeon E7 v3/Xeon E5 v3/Core i7 DMA Channel 4
/0/4.5                    generic        Xeon E7 v3/Xeon E5 v3/Core i7 DMA Channel 5
/0/4.6                    generic        Xeon E7 v3/Xeon E5 v3/Core i7 DMA Channel 6
/0/4.7                    generic        Xeon E7 v3/Xeon E5 v3/Core i7 DMA Channel 7
/0/5                      generic        Xeon E7 v3/Xeon E5 v3/Core i7 Address Map, VTd_Misc, System Management
/0/5.1                    generic        Xeon E7 v3/Xeon E5 v3/Core i7 Hot Plug
/0/5.2                    generic        Xeon E7 v3/Xeon E5 v3/Core i7 RAS, Control Status and Global Errors
/0/5.4                    generic        Xeon E7 v3/Xeon E5 v3/Core i7 I/O APIC
/0/46                     generic        Xeon E7 v3/Xeon E5 v3/Core i7 QPI Link 0
/0/47                     generic        Xeon E7 v3/Xeon E5 v3/Core i7 QPI Link 0
/0/48                     generic        Xeon E7 v3/Xeon E5 v3/Core i7 QPI Link 0
/0/49                     generic        Xeon E7 v3/Xeon E5 v3/Core i7 QPI Link 1
/0/4a                     generic        Xeon E7 v3/Xeon E5 v3/Core i7 QPI Link 1
/0/4b                     generic        Xeon E7 v3/Xeon E5 v3/Core i7 QPI Link 1
/0/4c                     generic        Xeon E7 v3/Xeon E5 v3/Core i7 R3 QPI Link 0 & 1 Monitoring
/0/4d                     generic        Xeon E7 v3/Xeon E5 v3/Core i7 R3 QPI Link 0 & 1 Monitoring
/0/4e                     generic        Xeon E7 v3/Xeon E5 v3/Core i7 R3 QPI Link 0 & 1 Monitoring
/0/4f                     generic        Xeon E7 v3/Xeon E5 v3/Core i7 Unicast Registers
/0/50                     generic        Xeon E7 v3/Xeon E5 v3/Core i7 Unicast Registers
/0/51                     generic        Xeon E7 v3/Xeon E5 v3/Core i7 Unicast Registers
/0/52                     generic        Xeon E7 v3/Xeon E5 v3/Core i7 Unicast Registers
/0/53                     generic        Xeon E7 v3/Xeon E5 v3/Core i7 Unicast Registers
/0/54                     generic        Xeon E7 v3/Xeon E5 v3/Core i7 Unicast Registers
/0/55                     generic        Xeon E7 v3/Xeon E5 v3/Core i7 Unicast Registers
/0/56                     generic        Xeon E7 v3/Xeon E5 v3/Core i7 Unicast Registers
/0/57                     generic        Xeon E7 v3/Xeon E5 v3/Core i7 Buffered Ring Agent
/0/58                     generic        Xeon E7 v3/Xeon E5 v3/Core i7 Buffered Ring Agent
/0/59                     generic        Xeon E7 v3/Xeon E5 v3/Core i7 System Address Decoder & Broadcast Registers
/0/5a                     generic        Xeon E7 v3/Xeon E5 v3/Core i7 System Address Decoder & Broadcast Registers
/0/5b                     generic        Xeon E7 v3/Xeon E5 v3/Core i7 System Address Decoder & Broadcast Registers
/0/5c                     generic        Xeon E7 v3/Xeon E5 v3/Core i7 PCIe Ring Interface
/0/5d                     generic        Xeon E7 v3/Xeon E5 v3/Core i7 PCIe Ring Interface
/0/5e                     generic        Xeon E7 v3/Xeon E5 v3/Core i7 Scratchpad & Semaphore Registers
/0/5f                     generic        Xeon E7 v3/Xeon E5 v3/Core i7 Scratchpad & Semaphore Registers
/0/60                     generic        Xeon E7 v3/Xeon E5 v3/Core i7 Scratchpad & Semaphore Registers
/0/61                     generic        Xeon E7 v3/Xeon E5 v3/Core i7 Home Agent 0
/0/62                     generic        Xeon E7 v3/Xeon E5 v3/Core i7 Home Agent 0
/0/63                     generic        Xeon E7 v3/Xeon E5 v3/Core i7 Integrated Memory Controller 0 Target Address, Thermal & RAS Registers
/0/64                     generic        Xeon E7 v3/Xeon E5 v3/Core i7 Integrated Memory Controller 0 Target Address, Thermal & RAS Registers
/0/65                     generic        Xeon E7 v3/Xeon E5 v3/Core i7 Integrated Memory Controller 0 Channel Target Address Decoder
/0/66                     generic        Xeon E7 v3/Xeon E5 v3/Core i7 Integrated Memory Controller 0 Channel Target Address Decoder
/0/67                     generic        Xeon E7 v3/Xeon E5 v3/Core i7 Integrated Memory Controller 0 Channel Target Address Decoder
/0/68                     generic        Xeon E7 v3/Xeon E5 v3/Core i7 Integrated Memory Controller 0 Channel Target Address Decoder
/0/69                     generic        Xeon E7 v3/Xeon E5 v3/Core i7 DDRIO Channel 0/1 Broadcast
/0/6a                     generic        Xeon E7 v3/Xeon E5 v3/Core i7 DDRIO Global Broadcast
/0/6b                     generic        Xeon E7 v3/Xeon E5 v3/Core i7 Integrated Memory Controller 0 Channel 0 Thermal Control
/0/6c                     generic        Xeon E7 v3/Xeon E5 v3/Core i7 Integrated Memory Controller 0 Channel 1 Thermal Control
/0/6d                     generic        Xeon E7 v3/Xeon E5 v3/Core i7 Integrated Memory Controller 0 Channel 0 ERROR Registers
/0/6e                     generic        Xeon E7 v3/Xeon E5 v3/Core i7 Integrated Memory Controller 0 Channel 1 ERROR Registers
/0/6f                     generic        Xeon E7 v3/Xeon E5 v3/Core i7 DDRIO (VMSE) 0 & 1
/0/70                     generic        Xeon E7 v3/Xeon E5 v3/Core i7 DDRIO (VMSE) 0 & 1
/0/71                     generic        Xeon E7 v3/Xeon E5 v3/Core i7 DDRIO (VMSE) 0 & 1
/0/72                     generic        Xeon E7 v3/Xeon E5 v3/Core i7 DDRIO (VMSE) 0 & 1
/0/73                     generic        Xeon E7 v3/Xeon E5 v3/Core i7 Integrated Memory Controller 0 Channel 2 Thermal Control
/0/74                     generic        Xeon E7 v3/Xeon E5 v3/Core i7 Integrated Memory Controller 0 Channel 3 Thermal Control
/0/75                     generic        Xeon E7 v3/Xeon E5 v3/Core i7 Integrated Memory Controller 0 Channel 2 ERROR Registers
/0/76                     generic        Xeon E7 v3/Xeon E5 v3/Core i7 Integrated Memory Controller 0 Channel 3 ERROR Registers
/0/77                     generic        Xeon E7 v3/Xeon E5 v3/Core i7 Integrated Memory Controller 1 Target Address, Thermal & RAS Registers
/0/78                     generic        Xeon E7 v3/Xeon E5 v3/Core i7 DDRIO Channel 2/3 Broadcast
/0/79                     generic        Xeon E7 v3/Xeon E5 v3/Core i7 DDRIO Global Broadcast
/0/7a                     generic        Xeon E7 v3/Xeon E5 v3/Core i7 Integrated Memory Controller 1 Channel 0 Thermal Control
/0/7b                     generic        Xeon E7 v3/Xeon E5 v3/Core i7 DDRIO (VMSE) 2 & 3
/0/7c                     generic        Xeon E7 v3/Xeon E5 v3/Core i7 DDRIO (VMSE) 2 & 3
/0/7d                     generic        Xeon E7 v3/Xeon E5 v3/Core i7 DDRIO (VMSE) 2 & 3
/0/7e                     generic        Xeon E7 v3/Xeon E5 v3/Core i7 DDRIO (VMSE) 2 & 3
/0/7f                     generic        Xeon E7 v3/Xeon E5 v3/Core i7 Power Control Unit
/0/80                     generic        Xeon E7 v3/Xeon E5 v3/Core i7 Power Control Unit
/0/81                     generic        Xeon E7 v3/Xeon E5 v3/Core i7 Power Control Unit
/0/82                     generic        Xeon E7 v3/Xeon E5 v3/Core i7 Power Control Unit
/0/83                     generic        Xeon E7 v3/Xeon E5 v3/Core i7 Power Control Unit
/0/84                     generic        Xeon E7 v3/Xeon E5 v3/Core i7 VCU
/0/85                     generic        Xeon E7 v3/Xeon E5 v3/Core i7 VCU
/1               docker0  network        Ethernet interface
WARNING: output may be incomplete or inaccurate, you should run this program as super-user.
```