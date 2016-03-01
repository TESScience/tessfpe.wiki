The following documents how to use the Observatory Simulator with the `tessfpe` python module and its associated command line tools. This software can be found at:

[https://github.com/TESScience/FPE/](https://github.com/TESScience/FPE/)

## Installation

The only things that must be installed on the platform prior to using this software are:

1. A C/C++ compiler, such at gcc or llvm
2. Python 2.7 and Development Headers
3. Python [virtualenv](https://virtualenv.readthedocs.org/en/latest/)
4. [GIT](https://git-scm.com/)
5. The UNIX [make](http://linux.die.net/man/1/make) utility

To install in a sandboxed environment, run the following commands at command line:

```
# git clone https://github.com/TESScience/FPE.git
# make -C FPE install_testsuite
```

You might want to use a particular branch, such as `development` or `FPE-6.2-devel`.  If you want to install using a particular branch, type:

```
# git clone https://github.com/TESScience/FPE.git
# cd FPE
# git fetch origin <branch name>
# make install_testsuite
```

Installation will take some time, since `tessfpe` depends on [numpy](http://www.numpy.org/) and [pandas](http://pandas.pydata.org/) which require compilation.

### Reinstallation

If you need to reinstall the software for some reason, type:

```
# cd FPE/testsuite
# make reinstall
```

## Setting Up the Shell

First, you need to determine which shell script you are running.  Type:

```
# ps -p $$ | tail -1 | cut -d ' ' -f7
```

This will print out `bash` or `tcsh`.

  - If you are running `bash`, type:

```
# . FPE/testsuite/venv/bin/activate
```

  - If you are using `tcsh`, type:

```
# source FPE/testsuite/venv/bin/activate.csh
```

If for some reason you need to *reinstall* this software (for instance because there has been a revision), do the following:

```
# cd FPE
# git pull origin master
# make reinstall_testsuite
```

## CLI Tools

If you followed the above installation procedure, there will be a directory `FPE/testsuite/venv/bin` containing various scripts useful.

We describe these tests below:

The first script you will have to use is `load_wrapper`, to load the FPE wrapper.

### `load_wrapper`

This script loads the wrapper binary for the FPGA.

It is necessary to run this script **before** taking images or gathering housekeeping data.

It first performs some diagnostics to determine if it is necessary to load the wrapper.

***This script will not load the wrapper another wrapper has been properly loaded.***

Example Usage:

```
# load_wrapper 6.1.5
Wrapper version 6.1.5 has successfully been loaded ✓
# load_wrapper 6.1.5
Housekeeping reports sane values for reference voltages, *NOT* loading wrapper ✓
```

```
# load_wrapper --help
usage: load_wrapper [-h] [--FPE-number [N]] [--debug] wrapper_version

Load the FPE wrapper

positional arguments:
  wrapper_version   The version of the wrapper to load. Must be one of either
                    6.1.1, 6.0.5772, 6.1t.1, 6.1.4, 6.1t.4, 6.1.5, or 6.1t.5

optional arguments:
  -h, --help        show this help message and exit
  --FPE-number [N]  which FPE to use
  --debug           Enable debugging output
```

### `house_keeping`

This script measures the housekeeping and reports it to a table via command line.

It also looks up what the reference values should be for the Observatory Simulator when available

Example Usage:


```
# house_keeping --samples 20 --channels pt1000_sensor_2
Samples: 20
                 Expected    Average     STD
pt1000_sensor_2  -97.4000 C  -95.2357 C  0.0114 C
```

```
# house_keeping --samples 20 --channels pt1000_sensor_* --sort
Samples: 20
                  Expected     Average      STD
pt1000_sensor_1   -127.4300 C  -121.3892 C  0.0048 C
pt1000_sensor_10  77.1400 C    80.7185 C    0.1977 C
pt1000_sensor_11  126.1400 C   128.3806 C   0.0082 C
pt1000_sensor_12  23.9200 C    27.6500 C    0.0128 C
pt1000_sensor_2   -97.4000 C   -95.2586 C   0.0098 C
pt1000_sensor_3   -64.0900 C   -61.4833 C   0.0096 C
pt1000_sensor_4   -46.1800 C   -43.3878 C   0.0117 C
pt1000_sensor_5   -24.9500 C   -22.0041 C   0.0091 C
pt1000_sensor_6   0.5100 C     3.5735 C     0.0084 C
pt1000_sensor_7   22.1300 C    25.3609 C    0.0116 C
pt1000_sensor_8   45.1600 C    48.8051 C    0.1128 C
pt1000_sensor_9   48.2300 C    52.0098 C    0.1805 C
```

```
# house_keeping --help
usage: house_keeping [-h] [--FPE-number [N]] [--samples [N]] [--precision [N]]
                     [--channels CHANNELS [CHANNELS ...]] [--debug] [--sort]

Get the analogue housekeeping data for specified parameters

optional arguments:
  -h, --help            show this help message and exit
  --FPE-number [N]      which FPE to use
  --samples [N]         number of samples to take
  --precision [N]       number of digits of precision to use when outputting
  --channels CHANNELS [CHANNELS ...]
                        channels to report ; can accept UNIX-style wild cards
                        (defaults to *)
  --debug               Enable debugging output
  --sort                Sort the housekeeping channels
```

### `digital_house_keeping`

This returns the *digital* housekeeping as reported by the on-board FPGA.

Example Usage:

```
# digital_house_keeping
{
    "charge_pump_ena": 1,
    "cmd_sbit_err_cnt": 0,
    "force_status": 0,
    "frames_xmt": 1,
    "hsk_samples_per_frame": 32,
    "hsk_sbit_err_cnt": 0,
    "hsk_time_btn_samples": 5000,
    "hsk_time_conv": 16,
    "hsk_total_samples": 128,
    "leds_off": 0,
    "prg_fs_ptr": 0,
    "seq_sbit_err_cnt": 0,
    "test_mode": 0,
    "version": 2004
}
```

```
digital_house_keeping --help
usage: digital_house_keeping [-h] [--FPE-number [N]]

Get the digital housekeeping data

optional arguments:
  -h, --help        show this help message and exit
  --FPE-number [N]  which FPE to use
```

### `upload_fpe_program`

This script loads a sequencer program to the DHU, written in the sequencer *Domain Specific Language* (DSL).

See the [Sequencer Domain Specific Language Tutorial](https://github.com/TESScience/FPE/wiki/Sequencer-Domain-Specific-Language-Tutorial).

Example Usage:

```
# upload_fpe_program program.fpe
Loaded program from program.fpe
```

```
# upload_fpe_program --help
usage: upload_fpe_program [-h] [--FPE-number [N]] [--debug] [program]

Load a FPE sequencer DSL program to the DHU

positional arguments:
  program

optional arguments:
  -h, --help        show this help message and exit
  --FPE-number [N]  which FPE to use
  --debug           print debugging information
```

### `start_frames`

This script starts running frames.

Example Usage:

```
# start_frames
Starting frames...
```

```
# start_frames --help
usage: start_frames [-h] [--FPE-number [N]]

Start running frames

optional arguments:
  -h, --help        show this help message and exit
  --FPE-number [N]  which FPE to use
```

### `stop_frames`

This script starts running frames.

Example Usage:

```
# stop_frames
Frames Stopped...
```

```
# stop_frames --help
usage: stop_frames [-h] [--FPE-number [N]]

Stop running frames

optional arguments:
  -h, --help        show this help message and exit
  --FPE-number [N]  which FPE to use
```

### `observatory_simulator_version`

This script creates a UDP socket connection to the Observatory Simulator and prints the firmware version number, provided it is turned on and connected:

Example Usage:

```
# observatory_simulator_version
Observatory Simulator Version 1.7b - Dec  3 2015 11:11:20
```