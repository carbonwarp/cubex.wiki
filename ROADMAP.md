# Roadmap - Cubex

Cubex aims to implement its core functionality in-house using primitives provided by the Linux kernel. Third-party dependencies are currently used for supporting utilities and adjacent functionality where they reduce implementation complexity, accelerate development and help focuse on security. These dependencies are intended to be progressively replaced with in-house implementations if any ceilings hit.

OCI image processing is currently complemented by Buildah and Podman. Images are processed from these tools and converted into Cubex's local registry format for storage. The Cubex (subsystem and image) registry is currently not OCI-compliant, with OCI registry support planned.


For usability before a stable version, $HOME is binded and network is directly shared with host.

## IN PROGRESS

* opt-in for path bind, network (control over even ports), display, and others at subsystem startup so users can have different configuration at each start

* chroot to pivot_root
* cgroups and seccomp for more control

## NEXT I

* Remove images and subsystems by ID or name.
* make repo covering all deb, rpm, arch
* support for taking configuration for container startup from config files

## NEXT II

* Package Cubex for brew tap.
* Support for loading custom policies and profiles for subsystems
* Pre written custom policies and profiles for common use cases (ie. browser subsystem)

## FUTURE

* Port to BSD, macOS, and Windows through optimized emulation, virtualization, or any better alternative.

