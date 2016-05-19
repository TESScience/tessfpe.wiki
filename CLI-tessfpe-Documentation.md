The following documents how to use the Observatory Simulator with the `tessfpe` python module and its associated command line tools. This software can be found at:

[https://github.com/TESScience/tessfpe/](https://github.com/TESScience/tessfpe/)

The FPE FPGA firmware specification can be found at:

http://snebulos.mit.edu/projects/tess/file_cabinet/1/14011/14011_rD.pdf

## Development Installation

1. gcc or llvm
2. [GIT](https://git-scm.com/)
3. The UNIX [make](http://linux.die.net/man/1/make) utility

To install in a sandboxed environment, run the following commands at command line:

```bash
# git clone https://github.com/TESScience/tessfpe.git
# make -C tessfpe install_testsuite
```

Installation will take some time, since `tessfpe` depends on [numpy](http://www.numpy.org/) and [pandas](http://pandas.pydata.org/) which require compilation.

### Reinstallation

If you need to reinstall the software for some reason, type:

```bash
# cd tessfpe/testsuite
# make reinstall
```

If for some reason you need to *update and reinstall* this software (for instance because there has been a revision), do the following:

```
# cd tessfpe
# git pull origin master
# make reinstall_testsuite
```

## Setting Up the Shell

First, you need to determine which shell script you are running.  Type:

```bash
# ps -p $$ | tail -1 | cut -d ' ' -f7
```

This will print out `bash` or `tcsh`.

  - If you are running `bash`, type:

```bash
# source tessfpe/testsuite/tessfpe/bin/activate
```

  - If you are using `tcsh`, type:

```bash
# source tessfpe/testsuite/tessfpe/bin/activate.csh
```

<<<<<<< Updated upstream
If for some reason you need to *reinstall* this software (for instance because there has been a revision), do the following:

```bash
# cd tessfpe
# git fetch --tags
# git checkout $(git describe --tags `git rev-list --tags --max-count=1`)
# make reinstall_testsuite
```
=======
>>>>>>> Stashed changes

## Example Session
The following is an example of a data taking session using the CLI tools described in more detail below.  The example is intended to give a context for how a set of instructions would typically be used.

After power-up:

<<<<<<< Updated upstream
```bash
# . tessfpe/testsuite/tessfpe/bin/activate
=======
```
# cd ../tessfpe to get into /home/tess/tessfpe
then
# . tessfpe/testsuite/venv/bin/activate
>>>>>>> Stashed changes

# (tessfpe) load_wrapper
FPE_Wrapper-6.2.3.bin loaded successfully ok 

<<<<<<< Updated upstream
# (tessfpe) upload_fpe_program DolphinDance-1.0.fpe
Loaded program from DolphinDance-1.0.fpe

# (tessfpe) start_frames
=======
**TBD:  EdM: will sequencers be located in ../Sequencers?**
Yes or use Joel's convention OR use /home/tess/tessfpe/testsuite/sequencer_program/default_program.fpe

**TBD:  EdM: Where will data be stored?  /TESS/FPE7.0?**
Yes but use /IB_serial_number/dated folder
 
(venv)# upload_fpe_program DolphinDance-1.0.fpe
Loaded program from DolphinDance-1.0.fpe

**ADD: cd to storage location**

(venv)# start_frames
>>>>>>> Stashed changes
Starting frames...
```

Collect data in another terminal window, using `tess_obssim`. Then

```bash
# (tessfpe) stop_frames
Frames have been stopped and the FPE has been placed in debug mode

# (tessfpe) operating_parameters --set ccd1_parallel_low=-7.5
<...data output...>

# (tessfpe) house_keeping
<...data output...>

# (tessfpe) start_frames
etc.
```

## CLI Tools Description

If you followed the above installation procedure, there will be a directory `tessfpe/scripts` containing various useful scripts. These provide a number of important configuration and test functions. Once the virtual environment is activated, they can be run from anywhere, however it is recommended you run them from /tessfpe/testsuite and relocate any generated files to an appropriate storage location.

We describe these functions below.  Note that using the `--help` argument for any script will display the options for that script.

After power up, the FPGA is unconfigured.  Thus, the load_wrapper script must be run.

### `load_wrapper`

This script loads the binary image file for the FPGA, as well as three of the five required memory blocks, namely the register, housekeeping, and CLV memories.

It first performs some diagnostics to determine if it is necessary to load the image file, specifically by checking several key voltages for correct values.

***This script will not load the image file if another image file has been properly loaded. However, it can be forced to do so using the `--force` argument listed in the help.***

Example Usage:

```bash
# load_wrapper
FPE_Wrapper-6.2.4.bin loaded successfully ok

# load_wrapper
Housekeeping reports sane values for reference voltages, *NOT* loading wrapper ok
```

```bash
# load_wrapper --help
usage: load_wrapper [-h] [--FPE-number [N]] [--debug] wrapper_version

Load the FPE wrapper

positional arguments:
  fpe_wrapper_binary    Name of a specified binary file to upload; if none
                        specified defaults to uploading the version: '6.2.3'.
                        If a known version is specified instead of a file,
                        that version will be used

optional arguments:
  -h, --help            show this help message and exit
  --wrapper-version WRAPPER_VERSION
                        The version of the wrapper to load. Must be one of
                        either 6.1.1, 6.0.5772, 6.1t.1, 6.1.4, 6.1t.4, 6.1.5,
                        6.1t.5, or 6.2.3
  --FPE-number [N]      which FPE to use
  --debug               Enable debugging output
  --force               Force (re)load the wrapper
  --dhu-reset           Reset the DHU before loading
```

### `house_keeping`

This script collects housekeeping data and reports it to a table via command line.  The default is to provide all 128 analog values, but  it can be given arguments which allow selecting of specific channels, or sets of channels. Conversion to engineering units is automatic.

It will also compare the reported values to a specified set of expected values. 

Note also that, when requesting samples > 1, the script reports the average value and standard deviation of the samples for each channel.

Example Usage:

```bash
# house_keeping --samples 20 --channels pt1000_sensor_2
Samples: 20
                 Expected    Average     STD
pt1000_sensor_2  -97.4000 C  -95.2357 C  0.0114 C
```

```bash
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

```bash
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

### `upload_fpe_program`

This script loads the sequencer and program memories to the FPGA.  It compiles these from an input 'sequencer program' written in the sequencer *Domain Specific Language* (DSL). Such sequencer programs will have file names in the form 'program.fpe'.

See the [Sequencer Domain Specific Language Tutorial](https://github.com/TESScience/tessfpe/wiki/Sequencer-Domain-Specific-Language-Tutorial).

Note: This script does not save the sequencer and program memory block binaries before uploading them.  To do so, use the `compile_fpe_programs` and `compile_fpe_sequences` scripts described below.

Example Usage:

```bash
# upload_fpe_program program.fpe
Loaded program from program.fpe
```

```bash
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

### `compile_fpe_programs`
This script compiles a .fpe file (such as UpAndRunning.fpe), created with the FPE Domain Specific Language, into a program memory binary file which can be uploaded to the FPE FPGA.  Note that this function is performed by the `upload_fpe_program` script before it uploads the memory files.  However, `upload_fpe_program` does not store the compiled binaries.  The `compile_fpe_programs` script was created to allow archiving of program memory binary files.

Example usage:

```
# compile_fpe_programs UpAndRunning.fpe 
Wrote /tmp/tmpLzFYEoPrgMem.bin
```

The path to the fpe file can be specified, for example

```
# compile_fpe_programs /Path/UpAndRunning.fpe 
Wrote /tmp/tmphqFagvPrgMem.bin
```


The destination file can be specified, as in

```
# compile_fpe_programs /Path/UpAndRunning.fpe UpAndRunningPgm.bin
Wrote UpAndRunningPgm.bin
```
```
# compile_fpe_programs --help
usage: compile_fpe_programs [-h] [program] [output_file_name]

Compile the programs from code written in the FPE Sequencer DSL to a binary
file.

positional arguments:
  program           A file containing the sequencer DSL code; if no file is
                    specified then /dev/stdin is read.
  output_file_name  A file name for where to write the binary encoding of the
                    programs specified in the input; if no file is specified
                    then a random temporary file will be generated.

optional arguments:
  -h, --help        show this help message and exit
```

### `compile_fpe_sequences`
This script compiles a .fpe file (such as UpAndRunning.fpe), created with the FPE Domain Specific Language, into a sequencer memory binary file which can be uploaded to the FPE FPGA.  Note that this function is performed by the `upload_fpe_program` script before it uploads the memory files.  However, `upload_fpe_program` does not store the compiled binaries.  The `compile_fpe_sequences` script was created to allow archiving of sequencer memory binary files.

Example usage:

```
# compile_fpe_sequences UpAndRunning.fpe 
Wrote /tmp/tmpyt72ckSeqMem.bin
```

The path to the fpe file can be specified, for example

```
# compile_fpe_sequences /Path/UpAndRunning.fpe 
Wrote /tmp/tmpn4Bc4nSeqMem.bin
```


The destination file can be specified, as in

```bash
# compile_fpe_sequences /Path/UpAndRunning.fpe UpAndRunningSeq.bin
Wrote UpAndRunningSeq.bin
```

```bash
# compile_fpe_sequences --help
usage: compile_fpe_sequences [-h] [program] [output_file_name]

Compile the sequences from code written in the FPE Sequencer DSL to a binary
file.

positional arguments:
  program           A file containing the sequencer DSL code; if no file is
                    specified then /dev/stdin is read.
  output_file_name  A file name for where to write the binary encoding of the
                    sequences specified in the input; if no file is specified
                    then a random temporary file will be generated.

optional arguments:
  -h, --help        show this help message and exit

```
  
### `start_frames`

This script starts running frames.  Note that capturing pixel data must be done with the tess_obssim program.

Example Usage:

```bash
# start_frames
Starting frames...
```

```bash
# start_frames --help
usage: start_frames [-h] [--FPE-number [N]]

Start running frames

optional arguments:
  -h, --help        show this help message and exit
  --FPE-number [N]  which FPE to use
```

### `stop_frames`

This script stops running frames and puts the FPE back into the Debug state, from which it can receive further commands.

Example Usage:

```bash
# stop_frames
Frames have been stopped and the FPE has been placed in debug mode
```

```bash
# stop_frames --help
usage: stop_frames [-h] [--FPE-number [N]]

Stop running frames

optional arguments:
  -h, --help        show this help message and exit
  --FPE-number [N]  which FPE to use
```

### `operating_parameters`
TBD

### `compile_operating_parameters`
TBD

### `rtd_test`
TBD

### `voltage_test`
TBD

### `bias_test`
TBD

### `frames_running_status`
TBD

### `tessfpe_version`
TBD

### `observatory_simulator_version`

This script creates a UDP socket connection to the Observatory Simulator and prints the firmware version number, provided it is turned on and connected:

Example Usage:

```bash
# observatory_simulator_version
Observatory Simulator Version 1.7d - Feb 29 2016 13:57:59
```
### `digital_house_keeping`

This returns the *digital* housekeeping as reported by the on-board FPGA.

Example Usage:

```bash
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
**Useful Tip:**
Bits 10:6 of the "version" field represent the hard-wired serial number bits of the Interface Board being read.

```bash
digital_house_keeping --help
usage: digital_house_keeping [-h] [--FPE-number [N]]

Get the digital housekeeping data

optional arguments:
  -h, --help        show this help message and exit
  --FPE-number [N]  which FPE to use
```
<<<<<<< Updated upstream

### `scan_plots`
=======
### `scan_plot`
TBD
### `./scan_plots.sh`
>>>>>>> Stashed changes
TBD