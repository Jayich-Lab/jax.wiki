## Links
* [ARTIQ repository](https://github.com/m-labs/artiq)
* [ARTIQ stable documentation](https://m-labs.hk/artiq/manual/)
* [ARTIQ beta documentation](https://m-labs.hk/artiq/manual-beta/)

## ARTIQ introduction

ARTIQ is software that allows real-time communication with ARTIQ-compatible hardware (_e.g._, [sinara hardware](https://github.com/sinara-hw), check the Wiki pages within). Typically, ARTIQ communicates with ethernet connections between the core device ([Kasli](https://github.com/sinara-hw/Kasli)), and enables controlling multiple Kasli's at the same time (DRTIO). Kaslis are typically connected together using fibers. Each Kasli can connect to a number of devices (_e.g._, TTL in/out boards (BNC/SMA DIO), rf synthesizers (Urukul), etc.), and controls these devices.

An distinction of ARTIQ with some other control platform (e.g., pulser) is that you can write code to run in Kasli. This allows writing complex pulse sequences without worrying about using up the memory in the device, and allows pulse sequences to be changed in real time.

The ARTIQ documentation is likely the most helpful source (though not complete and may be slightly outdated). If you are working with a new system, the first step is to establish communication between the computer and the Kasli, and run some simple test programs (_e.g._, TTL outputs).


### Writing experiments
To understand ARTIQ, start by reading the important chapters in the ARTIQ manual. For writing an experiment you should read through the following (sequential) sections of the ARTIQ beta manual:

* [ARTIQ Real-Time I/O Concepts](https://m-labs.hk/artiq/manual-beta/rtio.html) 
* [Getting started with the core language](https://m-labs.hk/artiq/manual-beta/getting_started_core.html) 
* [Compiler](https://m-labs.hk/artiq/manual-beta/compiler.html) 
* [Getting started with the management system](https://m-labs.hk/artiq/manual-beta/getting_started_mgmt.html)
 [Core Device](https://m-labs.hk/artiq/manual-beta/core_device.html), [Management system](https://m-labs.hk/artiq/manual-beta/management_system.html), and [The environment](https://m-labs.hk/artiq/manual-beta/environment.html) through [Getting started with the management system](). 

When you write an experiment, you will also need to refer to 
* [Core language reference](https://m-labs.hk/artiq/manual-beta/core_language_reference.html)
* [Core drivers reference](https://m-labs.hk/artiq/manual-beta/core_drivers_reference.html) 

..._a lot_.


### Computer setup and management
To understand how ARTIQ is setup on a computer read:

* [Management system](https://m-labs.hk/artiq/manual-beta/management_system.html) 
* [The environment](https://m-labs.hk/artiq/manual-beta/environment.html)

When managing ARTIQ on a computer [Utilities](https://m-labs.hk/artiq/manual-beta/utilities.html) is helpful.

## Set up hardware and software

Follow [hardware setup](https://github.com/Jayich-Lab/jax/wiki/Hardware-Setup) and [software setup](https://github.com/Jayich-Lab/jax/wiki/Software-Setup) pages.

## Run ARTIQ control software

ARTIQ control relies on `artiq_master`. It handles communications with the hardware and scheduling experiments. It allows provides data saving and parameter storing capabilities but we don't use these capabilities. We use `vault` labrad server for data saving, and `parameter_bank` for storing parameters.

We run `artiq_master` automatically when we run the `artiq` labrad server. If the `artiq` server is stopped, `artiq_master` is terminated too. The `artiq` server provides functions to control experiments and get/set DDS or TTL parameters.

After running `artiq_master`, the ARTIQ dashboard can be opened by running `artiq_dashboard` in a command line. It connects to `artiq_master` and provides GUI to control ARTIQ. It can create and destroy GUIs based on PyQt5 on-demand in the dashboard while showing logs for all GUIs.

## ARTIQ applets

GUI clients should be written as ARTIQ applets. Applets can be created dynamically in the dashboard, so they can be turned on only when needed, and they can turned off and on without restarting the dashboard. The log display in the dashboard provides a good way to debug those applets.

Use `$python -m __applet_path__` in the applet window of the dashboard to run an applet. The `__applet_path__` is the same as how you would import the module (e.g., `$python -m jax.applets.dds`).

See [ARTIQ applets](https://github.com/Jayich-Lab/jax/wiki/ARTIQ-Applets) for more details about writing an applet.

## ARTIQ experiment

ARTIQ experiments can be used to control both sinara hardware or any other hardware. See [ARTIQ experiments](https://github.com/Jayich-Lab/jax/wiki/ARTIQ-Experiment) for more details.