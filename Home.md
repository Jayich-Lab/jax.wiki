Welcome to the jax wiki!

This wiki covers how our group uses ARTIQ and jax, and most importantly how we use ARTIQ and pylabrad together.

For development, we should try not to modify `artiq`, and use modules in `jax` as wrappers to extend `artiq` features. Experiment-specific code should be in experiment-specific repositories.