        $str = 'post';

        if ($str == 'post') {
            echo "String";
        }
        // String - 0.0000360012

        if ((string) $str === 'post') {
            echo "String";
        }
        // String - 0.0000028610

        if (strcmp($str, 'post') == 0) {
            echo "String";
        }
        // String - 0.0000040531

***

## PHP

> $ php -v

> PHP 5.6.30 (cli) (built: Jan 19 2017 08:09:42) 

> Copyright (c) 1997-2016 The PHP Group

> Zend Engine v2.6.0, Copyright (c) 1998-2016 Zend Technologies

***

## Linux 2.6.32-642.15.1.el6.x86_64 #1 SMP Fri Feb 24 14:31:22 UTC 2017 x86_64 x86_64 x86_64 GNU/Linux

> $ lscpu

> Architecture:          x86_64

> CPU op-mode(s):        32-bit, 64-bit

> Byte Order:            Little Endian

> CPU(s):                4

> On-line CPU(s) list:   0-3

> Thread(s) per core:    1

> Core(s) per socket:    4

> Socket(s):             1

> NUMA node(s):          1

> Vendor ID:             AuthenticAMD

> CPU family:            18

> Model:                 1

> Model name:            AMD Athlon(tm) II X4 641 Quad-Core Processor

> Stepping:              0

> CPU MHz:               2799.789

> BogoMIPS:              5599.57

> Virtualization:        AMD-V

> L1d cache:             64K

> L1i cache:             64K

> L2 cache:              1024K

> NUMA node0 CPU(s):     0-3

***

## RAM

> $ free -h
>              total       used       free     shared    buffers     cached

> Mem:          3.7G       3.6G       123M        96K        70M       180M

> -/+ buffers/cache:       3.3G       374M

> Swap:         3.8G       363M       3.5G