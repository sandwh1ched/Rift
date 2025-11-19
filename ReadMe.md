# The Rift project
## Synopsis
Rift is a general-purpose operating system and a distribution of Arch Linux.
It allows for full, fine-grained control over (almost) all aspects of the OS.

### Initialization system
Currently, Rift will only support its custom initialization system, Dima.
Other initialization systems will be supported eventually, with an exception
of [systemd](https://systemd.io). Just use standard Arch Linux if you want it.

### Packages
Rift uses Arch Linux stock repos in combination with the `rift` repo that
provides custom packages and service definitions for daemons, such as `base-rift`.

## Licensing
The entire project is licensed under the BSD 3-clause license. See `LICENSE`.