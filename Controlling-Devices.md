## urukul

* `dds.init()` and `urukul.init()` must be called at least once before the channels can be used. After reboot the hardware, typically the `init` functions do not need to be called again. However, in case of some kasli errors (e.g. set a instance attribute that is `TStr` type in the kernel), the `init` functions need to be called to reset the boards.

* Amplitude and frequency modulation on urukul: https://forum.m-labs.hk/d/315-amplitude-andor-frequency-modulation-on-urukul