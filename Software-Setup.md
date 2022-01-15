## Setup ARTIQ software on a computer

Among the following steps, some steps are only required for computers that actually controls the Sinara hardware. These steps are labeled as _(control only)_.

### Prerequisites

A Windows computer with Anaconda is needed. ARTIQ should work on Linux (probably with significant speed gain when compiling experiments), and with other package managers (_e.g._, nix), but we have not tried those things yet.

All code should be stored in "C:\Users\scientist\code" (needs to be included in the `PYTHONPATH` environment variable). `pydux` repository is required. There should be a folder called `config` in the `code` folder. Copy "artiq_config.py" from `code/pydux/lib/config` to `code/config`. This file needs to be modified later.

### Create a python environment

The following code creates a new environment named `artiq` with ARTIQ with required packages. Currently we use ARTIQ 7 which is the beta version of ARTIQ. When ARTIQ 7 becomes stable we should likely use `https://conda.m-labs.hk/artiq` in the first command below. Clone [`artiq`](https://github.com/Jayich-Lab/artiq) to "C:\Users\scientist\code".

```bat
conda config --prepend channels https://conda.m-labs.hk/artiq-beta
conda config --append channels conda-forge
conda create -n artiq python=3.8
```

To activate the environment, run

```bat
activate artiq
```

Run the following code to and install artiq in the developer mode. We use `setup.py` directly rather than `conda develop` as `conda develop` does not handle entry points (commands such as `artiq_master` would be missing).

```bat
pip install PyQt5 pyqtgraph  # conda will install an old version, so we use pip here.
cd C:\Users\scientist\code\artiq
python setup.py develop
conda install artiq --only-deps
```

Install packages required by LabRAD in this environment too. `cd` to "C:\Users\scientist\code\pydux", and then run

```bat
pip install -r requirements.txt
```

_(control only)_ Install additional packages for controlling hardware. See the commented items in `requirements.txt` for examples.

### Set up additional code bases

_(control only)_ Clone [`jax`](https://github.com/Jayich-Lab/jax) to "C:\Users\scientist\code".

_(control only)_ Create `C:\Users\scientist\code\artiq_master` folder, and this is the folder we run `artiq_master` in. Set "artiq_master_directory" key in `artiq_config.py` to this folder. Copy devices.db (see [Hardware Setup](https://github.com/Jayich-Lab/jax/wiki/Hardware-Setup)) to this folder.

_(control only)_ Choose a data folder, likely "C:\Users\scientist\data\__computer_name__". Define environment variable `H5FOLDER` as this folder. Sync this folder to "My Drive\data\__computer_name__" daily.

_(control only)_ The computer may have a repository storing experiment-specific control code (e.g., spock/bones). The repository should be cloned in the "code" folder if not already there. Experiment-specific applets and experiments should be placed in this repository (ARTIQ experiment repository). Change "artiq_master_command" in `artiq_config.py` to `artiq_master -g -r __repository_path__ --bind=__ip_address__ --experiment-subdir experiments\run`. `-g` allows repository version control with ARTIQ experiments, i.e., only code that has been committed will be used when running an experiment. [Git hooks](https://github.com/Jayich-Lab/artiq_exps/tree/main/.githooks) can be used to automatically refresh the repository. `__ip_address__` is the public IP address of the computer. `--experiment-subdir` sets the subdirectory in the repository that all experiments are saved in.

_(control only)_ Create "experiment/tools" folder in the ARTIQ experiment repository. Add `__init__.py` in all new folders created. Create "initialize_sinara.py" and "pmt.py" in this folder. The two files should contain `_InitializeSinara` which inherits from `jax.experiments.common.initialize_sinara.InitializeSinara`, and `_PMT` which inherits from `jax.experiments.common.pmt.PMT`. Set "initialization_experiment" in `artiq_config.py` to `("experiments\\tools\\initialie_sinara.py", "_InitializeSinara")`, and set "background_experiment" in `artiq_config.py` to `("experiments\\tools\\pmt.py", "_PMT")`. The underscores hides the two experiment from the experiment scanner.