ARTIQ experiments perform programmed sequences of control, analysis, and data saving. ARTIQ experiments are almost the sole method to interact with ARTIQ controlled hardware (_e.g._, Urukuls, TTLs). Therefore, even basic functionalities of ARTIQ control, such as turning on/off a DDS channel, needs to be done using an experiment.

## Basics of ARTIQ experiments

Some of the information in this section can be found in the manual, and some important parts are summarized here. Check the ARTIQ manual for the details. We also extend on the ARTIQ experiment structure.

### ARITQ experiment inheritance structure

ARTIQ experiments derive from a base experiment class and a base environment class. Specific details, such as experiment-specific parameters, pulse sequence, and data analysis (if applicable), are defined in the base experiment class. Utility functions, such as data saving protocol, helper functions to set DDS/TTL, are defined in the base environment class.

#### Base environments

All base environment classes inherit from `artiq.language.environment.HasEnvironment`. This class provides functionalities with getting sinara devices, saving data (using ARTIQ-specific protocols that we don't use), loading parameters (using ARTIQ-specific protocols that we don't use). We built a few base environment classes on top of it to implement our protocols and to help writing an ARTIQ experiment.

`jax.JaxEnvironment` (see `jax/__init__.py`) inherits directly from the `HasEnvironment` class and helps with connecting to labrad, loading parameters and drift trackers, and saving data. This class overloads some functions in the `HasEnvironment` class, e.g. `set_dataset`., to implement how we save data. This environment should be used if you write an experiment that does not need the sinara system (e.g. an experiment for monitoring wavemeter frequencies). With an computer that has no sinara hardware connected, this should be the base environment to build upon.

`jax.SinaraEnvironment` inherits `jax.JaxEnvironment` and it adds helper functions for controlling the sinara system. For example, `turn_off_all_ddses` turns off all DDSes that an experiment uses, and should typically be called at the beginning of an experiment. Another example is `reset_sinara_hardware` which resets all DDSes and TTLs to pre-experiment values, which should be called at the end of an experiment.

Typically, there should be another one or two base environments inheriting from `JaxEnvironment` and/or `SinaraEnvironment` to implement setup-specific functions. 

#### Base experiments

All base experiment classes inherit from `artiq.language.environment.Experiment`.

`jax.JaxExperiment` inherits `Experiment` and only redirects method resolution order for `prepare` function. More details are included in the "ARTIQ experiment code structure" section below.

`jax.Scan` inherits `JaxExperiment` and it implements a structure for writing an scanning experiment (spectroscopy, etc.) with sinara hardware. It handles work such as setting up the sinara devices before and after the experiment, setting up data saving, and stepping through your scanned variable. If your experiment does not need to scan, you can still use this class (scan with only 1 data point) to keep your experiment structure uniform. Nearly all of our experiments should inherit from this class. See the `Scan` class docstring for details of how to use this class.

There should be many base experiment classes inheriting from `JaxExperiment` or `Scan` to implement experiment-specific functions.

#### ARTIQ experiments

An ARTIQ experiment can be run in the ARTIQ scheduler. We refer to this class as `ExperimentA` below. It should inherit from a base experiment `BaseExperimentA` (the first parent class), and a base environment `BaseEnvironment` (the second parent class). Typically `BaseExperimentA` is the experiment-specific one inheriting from `JaxExperiment` or `Scan`, and `BaseEnvironment` is the setup-specific one inheriting from `JaxEnvironment` or `SinaraEnvironment`.

Inherited function execution order:

"NI" means not implemented, which means the function are typically not reimplemented (overriden) in the corresponding class.

`__init__`: `ExperimentA` (NI) - `JaxEnvironment` - `HasEnvironment`. This function should not be implemented in other classes (unless you know what you are doing).

`build`: `ExperimentA` (NI) - `BaseExperimentA` (NI) - `JaxExperiment` (this step is only for redirecting `build` to `BaseEnvironment`) - `BaseEnvironment` - `SinaraEnvironment` - `JaxEnvironment`.

`prepare`: `ExperimentA` (NI) - `BaseExperimentA` (implemented) - `JaxExperiment` (this step is only for redirecting `prepare` to `BaseEnvironment`) - `BaseEnvironment` - `SinaraEnvironment` - `JaxEnvironment`.

`run`: `ExperimentA` (NI) - `BaseExperimentA` (maybe implemented) - `Scan` - `JaxExperiment`.

`analyze`: `ExperimentA` (NI) - `BaseExperimentA` (maybe implemented) - `Experiment`.

### ARTIQ experiment code structure

There are four functions that users can implement for an experiment: `build`, `prepare`, `run`, and `analyze`.

The `build` function is called when the experiment is loaded into the experiment explorer, and called again after the experiment is scheduled and before `prepare` is called. `build` function cannot interact with sinara hardware or LabRAD servers. In this experiment, users should define what devices the experiment will need to use and what parameters the experiment wants.

The `prepare` function is called when the experiment is ready to be run (after `build`). `prepare` function cannot interact with sinara hardware, but it can interact with LabRAD servers. When multiple experiments are scheduled, this function will be called when the experiment before it started the `run` function. Work such as loading parameters and defining the pulse sequence classes should be done in this class to reduce the run-time of an experiment.

The `run` function is called when the last experiment in the queue finishes running. All code that interacts with the sinara hardware should be defined in this function.

The `analyze` function is called after the `run` function finishes. It cannot interact with the sinara hardware. This function does not have to be implemented.

## Experiment pipelines

An experiment is scheduled in one of the pipelines. Each pipeline holds a queue of experiments and only one experiment can run in a pipeline. Experiments in different pipelines may run at the same time, but only one of them can access ARTIQ hardware. Therefore, we run all experiments that access sinara hardware in the "main" pipeline (default pipeline), Experiment can be scheduled with different priorities, so the highest priority experiment is at the top of the queue (despite possibly scheduled later). The current running experiment by default would not be stopped by a higher priority experiment, but the current experiment, if programmed to do so, can yield control to the higher priority experiment, and pause itself during then. Different priority of experiments allow for interleaved checks, spectroscopy, or a background experiment to be running when no experiment is scheduled.

## Kernel and host

In the `run` function, the experiment may talk to the hardware. All control of the hardware needs to happen as `@kernel` functions. Such kernel functions use "ARTIQ python", which is a subset of the python language. Check the manual for the syntax / keyword supported. See [ARTIQ python](https://github.com/Jayich-Lab/jax/wiki/ARTIQ-Python) for some additional notes. Kernel functions may do remote process call (RPC),  `@rpc`, to run code from the host (computer). Such functions may return values from host to device, as long as the values are ARTIQ python compatible.

Each time the host calls a kernel function, it would take time on the order of 1 to 10 seconds to compile the kernel code. Therefore, loops should be done in the kernel rather than the host code if possible.

Also, the overhead with a RPC is typically much less than the compile time of a kernel function, so try to use RPCs instead of going back and forth between kernel and host code.

## Real-time input and output

All kernel code is run on the processor on the Kasli board. They may control the ARTIQ hardware using real-time input and output (RTIO) to output TTL and DDS pulses. RTIO means that the output of the pulse sequence is not determined at the time that the kernel starts to run. The output parameters may change depends on input events (_e.g._, TTL high/low, PMT counts). It takes time for the processor to compute the output parameters, so the output events must be scheduled at a time in the future. While the output sequence runs, the processor continuously programs more events in the output sequence. If the an output event is programmed before the current time, an `RTIOUnderflow` error is raised. The user must add more delay time between events to prevent `RTIOUnderflow` from happening.

In some cases the experiment may not stop in case of an error (but the output may be incorrect), and an exception would not be raised (See [this discussion](https://github.com/m-labs/artiq/issues/1644)). Collisions are one of the most common errors among these. For these errors, `artiq_coremgmt log` must be run in the cmd to manually check.

### Experiment loading

When used with a repository to store experiments, in the dashboard experiment scheduler, only the committed changes run. All classes inheriting from `artiq.experiment.Experiment` are discovered as experiments, with the exception of experiment classes starting with an underscore `_` (good technique to hide utility experiments not needed in the dashboard). Another way to run the experiment is to use `artiq_run file_name.py`. `artiq_run` uses the latest version saved, instead of the code in the latest commit (needs to double check whether this is correct).

### Experiments we run

Experiments we run (note the distinction from a base experiment) need to inherit from a base experiment and an environment. The inheritance order must be (base_experiment, environment). Experiments we run should be placed in `__experiment_repo__/experiments`. See the experiments in jax/examples/experiments for some examples.

### Tool experiments

Tool experiments should be placed in `__experiment_repo__.experiments.tools`. These experiments are for special purposes (e.g., initialization or background running).

### Pulse sequences

An experiment that uses the ARTIQ hardware has a corresponding pulse sequence defined. The pulse sequence defines the RTIO control code, and can have nested sub pulse sequences. All pulse sequences are based on the `jax.Sequence` class, and should be placed in `__experiment_repo__/sequences`.