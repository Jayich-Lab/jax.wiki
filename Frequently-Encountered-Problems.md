In this page we summarize some of the problems we often encounter or may encounter, and link to related discussions if applicable. 

## General

Useful links:
* [ARTIQ issues](https://github.com/m-labs/artiq/issues)
* [M-Labs forum](https://forum.m-labs.hk/)
* [Documentation for beta version](https://m-labs.hk/artiq/manual-beta/)
* [Documentation for stable version](https://m-labs.hk/artiq/manual/)
* [M-Labs Git](https://git.m-labs.hk/M-Labs/)
* [Duke ARTIQ wiki](https://gitlab.com/duke-artiq/dax/-/wikis/pages): Great source for ARTIQ knowledge.
* [Bham ARTIQ examples](https://github.com/cnourshargh/Bham-ARTIQ-examples): A good source for starters.
* [Haffner ARTIQ procedures](https://github.com/HaeffnerLab/artiq-work-lattice): Some good work of combining ARTIQ with LabRAD. Also check their fork of ARTIQ.
* [ndscan](https://github.com/OxfordIonTrapGroup/ndscan): Oxford wrappers for ARTIQ experiments.
* [DAX](https://gitlab.com/duke-artiq): Duke wrappers for ARTIQ experiments.
* [Other resources](https://m-labs.hk/experiment-control/resources/)

If you have an issue/question (that cannot be resolved within the group), you can either raise an issue on the ARTIQ repo, or ask a question on the forum. The M-Labs developers are fairly responsive on both platforms. For a question very specific to our group, you can also send an email directly to M-Labs (where we purchase our sinara hardware from): helpdesk@m-\*\*\*s.hk (\*\*\* replaced by "lab").

## Setup

Follow the documentation for first-time setup. Some part of the documentation may be outdated (_e.g._, LED does not exist on Kasli v2.0). Some issues we have run into when first setting up a device:

* `artiq_master` or other commands give a "failed to create process." error. The cause is unknown. It seems to happen with `venv` set ups. Installing artiq in the non-editable mode seems to help (`pip install path/to/artiq`).

* Wrong Kasli firmware version. It should match the version of the artiq software used. Try `conda install artiq-board-kasli-ucsb` and refer to "Flashing gateware and firmware into the core device" section of the documentation. Some steps we took are listed below:
  - `conda install -c m-labs openocd`
  - `conda install artiq-board-kasli-ucsb`. The files are stored in artiq\board-support\kasli-ucsb. 
  - Download Zadig and install/replace the driver as the artiq manual described.
  - `artiq_flash -V ucsb`

* Check the "device_db.py" file is correct. If the hardware is updated or new gateware is added (for example, clock source is changed, or edge counters are added/removed), "device_db.py" file needs to be updated. Sébastien at M-Labs should be able to provide the correct file. We can generate the correct file too. See "Developing ARTIQ" in the manual and links below.

* Cannot install driver with Zadig on Windows: Sometimes it says driver installation is aborted but it still might be possible to use the USB connection with no problem.

* We have run into issues with ribbon eurocard extension module (EEM) cables. Some cables they sent to us were shorted between pins. M-Labs said the issue should be resolved with new cables.

* We have also run into issues with network (e.g. `artiq_coremgmt log` does not work). We found out the MTU was set incorrectly on the interface (usually 1500).

* UART logging: When the ethernet does not work or is not stable, the UART interface through the micro USB connector provides a more reliable debugging tool for the core device. You can use PUTTY to do serial connection with the port. For Kasli-SoC, it is the second COM port associated with the connection (if COM12-14 show up after connecting the cable, the correct port is COM13). The serial baud rate is 115200 and the flow control is None. Other parameters do not need to be changed. Then after connection, it will continuously display the UART logging info. To test the connection, run `artiq-coremgmt log` in another cmd window (in the correct python environment) after the UART connection is made. If the UART connection is successful, a line showing a new connection should appear on PUTTY (assuming the `log` command finishes successfully in the other window). Try other COM ports if it is not succeeded.

* AFWS client does not work: If the artiq package is installed via a method rather than `conda install artiq`, including editable installations or pip installations, the `artiq/_version.py` may not be set correctly and AFWS client may not work. In this case, you need to supply the `--rev <revision>` argument for `afws_client` too, where `<revision>` is the **full** SHA of the commit ID of the `artiq` repository. For example, as of 3/17/2023 we use the `release-7` branch with Mingyu's [[9/30/2022 commit|https://github.com/Jayich-Lab/artiq/commit/f3bf24d37433ed0fb0912f1d1385f077f0f18065]]:

```afws_client ucsb build afws_client_download_firmware ucsb6 --rev "f3bf24d37433ed0fb0912f1d1385f077f0f18065"```

You will be prompted for login credentials after running this command. The credentials can be found [[here|https://github.com/Jayich-Lab/jwiki/wiki/Passwords#m-labs-afws]]

Some other links about setup:
* https://forum.m-labs.hk/d/75-configuring-a-custom-kalsi-crate (Details about building a firmware by yourself)
* https://nixbld.m-labs.hk/project/artiq/channel/latest (You should be able to find the UCSB variant here)
* https://github.com/m-labs/artiq/issues/1207 (Using multiple types of DDSes with a single Kasli)
* https://forum.m-labs.hk/d/195-problems-building-gateware ("No space left on device" error)

## Experiment

* RTIOUnderflow error: The Kasli CPU cannot keep up with the RTIO update speed. This is one of the most often encountered errors. Several approaches can be used to solve this problem:    
  - Increase the time separation between pulses, so there is more time for the CPU to do required operations. Check `artiq.coredevice.core.Core.break_realtime` function for an example.    
  - Move calculation code out of the timing-crucial part. As multiplications and divisions are computationally expensive (takes tens of us to do), functions that need conversions from SI units to machine units should be moved out of timing-crucial parts if possible. If possible, do these calculations in `preparation` stage of the experiment to reduce the computation load in the kernel. Also, using `delay_mu` rather than `delay`, using `ad9910.set_mu` instead of `ad9910.set`, etc., could help with this issue. Fast-math flags sometimes help too. DDS profiles / RAM modulation can be used if the utmost performance is needed (a few us long pulses with varying parameters). See https://github.com/m-labs/artiq/issues/939 and https://forum.m-labs.hk/d/147-urukul-ad-9910-performance-queries.
  - Move remote procedure call (RPC) functions out of the timing-crucial part, and use asynchronous RPC where possible. Functions such as `print` takes hundreds of us to run. Functions to read out counts, timestamps often take a significant chunk of time too.
  - Direct memory access (DMA) may solve the issue but it has certain limits, and DMA is generally less tested than a real-time sequence.

* TypeError / AttributeError: Check types that you can use in a kernel. Note that the ARTIQ kernel only supports a subset of python functions, and only several numpy functions. ARTIQ does not support assigning a new experiment attribute in the kernel (the reason is that the attribute is undefined when the kernel finishes). ARTIQ does not support user-defined class instantiation in kernel right now, and does not guarantee that RPC can use a user-defined object (RPC can use basic ARTIQ types though). See https://github.com/m-labs/artiq/issues/1636.

* If anyone want to write an experiment, and you want inherit a base experiment and a base environment. For example, 
```
from jax import InfiniteLoop, SinaraEnvironment
class Experiment(InfiniteLoop, SinaraEnvironment):
    ...
```
This does not work because we only import the children object, however, the real initialization of the parent object happens in artiq code which take some arguement. So python wants to have a ```__init__()``` methed defined in our class, and pops a TypeError.
The solution is to wrtie in this way:
```
import jax
class Experiment(jax.InfiniteLoop, jax.SinaraEnvironment):
    ...
```
This will work since we import the entire module including the initialization part.

* AUX_DAC mismatch error with Urukul: This happens typically after a Underflow error or sometimes other type of errors (_e.g._, sequence error). See https://github.com/m-labs/artiq/issues/940 and https://github.com/m-labs/artiq/issues/1141. Sometimes running the experiment again solves the problem. Sometimes the Kasli needs to be power cycled.

* Sequence error: See the documentation, https://github.com/m-labs/artiq/issues/1081, and https://github.com/m-labs/artiq/issues/1637. Note that you will not see an exception for this error in the dashboard or in command-line output of artiq_master. You can see it in the core device log (`artiq_coremgmt log`). Note that this error can lead to many different results on the output pulse sequence. We have seen this error leading to disappearing of some DDS/TTL pulses, amplitude ramping when it should be constant, later pulse sequence error dependent on the state of a proceeding pulse, experiment stuck in run state and cannot finish, adding in RPCs or time delays changing the sequence behavior. See the links for possible ways to resolve the problem. Generally we should avoid rewinding a sequence too many times (try programming the sequence from early events to later events), avoid using pulses that spans many other events (separate a single `pulse` or `pulse_mu` to `on` and `off` events in such a case), and avoid doing many events at the same timestamp (they can be offset by 1 RTIO cycle, see `core.ref_multiplier`).

* Collisions: One tricky case of these is when setting multiple DDSes on the same urukul at the same time. `set_mu` of different channels on the same urukul must be separated by enough time. `with parallel` can sometimes lead to this error.

* There are some errors that only shows in the core device log, but not in the artiq_master log, including sequence error, collisions, and busy error. See the documentation. Note: after https://github.com/m-labs/artiq/pull/1791, some of the these errors will be shown in the artiq_master log. There might still be problems with DRTIO though.

* Empty array cannot be used in the kernel code, see https://github.com/m-labs/artiq/issues/1669.

* If a class wants an empty `kernel_invariants`, note that it cannot be set to `{}`. `{}` is a dict, not a set.

* Although not explicitly said in the documentation, some functions that interacts with the devices (e.g. `AD9910.set_mu`) changes the time cursor too.

## Applets

If an applet based on JaxApplet raises a `ReactorAlreadyInstalledError`, it is likely due to an incorrect labrad import. For an applet, all labrad imports need to happen after `twisted.internet.asyncioreactor` has been installed. If any class or module in `jax/__init__.py` imports labrad when loading, it would raise this error too.

If the dashboard cannot be opened, it could be possible that the dashboard config file was corrupted. Check the config file in USERFOLDER/AppData/local/m-labs/artiq.

## How to connect to the artiq using another network interface.

If you start ARTIQ master with a `--host` keyword, it only runs on the network interface specified. Without the keyword argument, it should be visible on all network interfaces that the computer is connected to. You might need to add those ports to the firewall inbound allowed rules to allow making connections on some of these interfaces.