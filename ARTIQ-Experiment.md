ARTIQ experiments perform programmed sequences of control, analysis, and data saving. ARTIQ experiments are almost the sole method to interact with ARTIQ controlled hardware (_e.g._, Urukuls, TTLs), aside from [MonInj](https://github.com/m-labs/artiq/blob/master/artiq/dashboard/moninj.py), which supports limited access for TTLs. Therefore, even basic functionalities of ARTIQ control, such as turning on/off a DDS channel, needs to be done using an experiment.

## Basics of ARTIQ experiments

Many of the information in this section can be found in the manual, and some important parts are summarized here. Check the ARTIQ manual for the details.

### Experiment structure

ARTIQ experiments derive from from a base experiment class (e.g., jax.experiment.jax_experiment) and a base environment class (e.g., jax.environment.jax_environment). There are in general three functions that should be implemented in an experiment class: `build`, `prepare`, and `run`. `build` function sets the devices needed and defines the required parameters. `prepare` function is run when the experiment is scheduled, and pre-running computational heavy work should be done here. `run` function actually conducts the experiment, and may interact with hardware.

### Experiment pipelines

An experiment is scheduled in one of the pipelines. Each pipeline holds a queue of experiments and only one experiment can run in a pipeline. Experiments in different pipelines may run at the same time, but only one of them can access ARTIQ hardware. Therefore, we run all experiments that access sinara hardware in the "main" pipeline (default pipeline), Experiment can be scheduled with different priorities, so the highest priority experiment is at the top of the queue (despite possibly scheduled later). The current running experiment by default would not be stopped by a higher priority experiment, but the current experiment, if programmed to do so, can yield control to the higher priority experiment, and pause itself during then. Different priority of experiments allow for interleaved checks, spectroscopy, or a background experiment to be running when no experiment is scheduled.

### Kernel and host

In the `run` function, the experiment may talk to the hardware. All control of the hardware needs to happen as `@kernel` functions. Such kernel functions use "ARTIQ python", which is a subset of the python language. Check the manual for the syntax / keyword supported. See [ARTIQ python](https://github.com/Jayich-Lab/jax/wiki/ARTIQ-Python) for some additional notes. Kernel functions may do remote process call (RPC),  `@rpc`, to run code from the host (computer). Such functions may return values from host to device, as long as the values are ARTIQ python compatible.

Each time the host calls a kernel function, it would take time on the order of 1 to 10 seconds to compile the kernel code. Therefore, loops should be done in the kernel rather than the host code if possible.

Also, the overhead with a RPC is typically much less than the compile time of a kernel function, so try to use RPCs instead of going back and forth between kernel and host code.

### Real-time input and output

All kernel code is run on the processor on the Kasli board. They may control the ARTIQ hardware using real-time input and output (RTIO) to output TTL and DDS pulses. RTIO means that the output of the pulse sequence is not determined at the time that the kernel starts to run. The output parameters may change depends on input events (_e.g._, TTL high/low, PMT counts). It takes time for the processor to compute the output parameters, so the output events must be scheduled at a time in the future. While the output sequence runs, the processor continuously programs more events in the output sequence. If the an output event is programmed before the current time, an `RTIOUnderflow` error is raised. The user must add more delay time between events to prevent `RTIOUnderflow` from happening.

In some cases the experiment may not stop in case of an error (but the output may be incorrect), and an exception would not be raised (See [this discussion](https://github.com/m-labs/artiq/issues/1644)). Collisions are one of the most common errors among these. For these errors, `artiq_coremgmt log` must be run in the cmd to manually check.

### Experiment loading

When used with a repository to store experiments, in the dashboard experiment scheduler, only the committed changes run. All classes inheriting from `artiq.experiment.Experiment` are discovered as experiments, with the exception of experiment classes starting with an underscore `_` (good technique to hide utility experiments not needed in the dashboard). Another way to run the experiment is to use `artiq_run file_name.py`. `artiq_run` uses the latest version saved, instead of the code in the latest commit (needs to double check whether this is correct).

## Our experiment structure

### Base experiments

Base experiments helps to write the `run` function.

`jax.experiments.jax_experiment.JaxExperiment` is the lowest experiment level an experiment should inherit. It does not contain useful code as of now. It only inherits from `artiq.experiment.Experiment` and modifies the parent to be compatible with our experiment inheritance structure.

We should add more base experiments in `jax.experiments` that handles 1D and 2D scans. They should inherit from `JaxExperiment`.

Experiment-specific base experiments may be helpful too. For example, a base experiment that initializes the ion in a specific Zeeman level in the ground state may be helpful.

### Environments

Environments helps to write all three functions, `build`, `prepare`, and `run`, and it contains helper functions to do specific work.

`jax.experiments.jax_environment.JaxEnvironment` is the lowest environment level. It handles connection to labrad and have helper functions for data saving, parameter and drift tracker handling).

`jax.experiments.sinara_environment.SinaraEnvironment` inherits from `JaxEnvironment` and includes helper functions for handling the sinara device (e.g. turning off all DDSes at the start of the experiment, resetting hardware at the end).

In experiment-specific repository there should be one additional environment inheriting from `JaxEnvironment` or `SinaraEnvironment` (dependent on whether it controls sinara hardware), and the environment should define additional helper functions for experiment-specific work (e.g. define experiment-specific parameters).

### Experiments we run

Experiments we run (note the distinction from a base experiment) need to inherit from a base experiment and an environment. The inheritance order must be (base_experiment, environment). Experiments we run should be placed in `__experiment_repo__/experiments`. See the experiments in jax/experiments/examples for some examples.

### Misc/utility experiments

We have a few utility experiments in `__experiment_repo__.experiments.misc`. These experiments are for special purposes (initialization or background running).

### Pulse sequences

An experiment that uses the ARTIQ hardware has a corresponding pulse sequence defined. The pulse sequence defines the RTIO control code, and can have nested sub pulse sequences. All pulse sequences are based on the `jax.sequences.Sequence` class, and should be placed in `__experiment_repo__/sequences`.