# Compliance

Contributing
By submitting a contribution to this project, you agree that the contribution may be distributed, modified, and otherwise used as part of the project under the project's dual-license terms:

GNU General Public License, version 2.0 only (GPL-2.0-only); or
BSD 2-Clause License (BSD-2-Clause).
The project is licensed under:

GPL-2.0-only OR BSD-2-Clause

You retain copyright in your contribution unless you explicitly transfer that copyright to another party. By submitting a contribution, you grant the project and its users the rights necessary to use and distribute your contribution under either of the licenses above.

Contributions must be submitted by their copyright holder or by someone authorized to submit them under these terms.

If your contribution contains material that you did not create, you must have the necessary rights and permissions to submit that material under these terms and must identify any applicable third-party licensing requirements.

By submitting a contribution, you confirm that you have read and agree to these contribution licensing terms.

# Contribute

Thank you and welcome. The src/ directory mirrors the structure of usr/. Even on distributions that use a different top-level directory, the usr/ hierarchy for binaries, libraries, and commands remains identical. This layout reflects the software's intended internal filesystem structure, using absolute paths for storage locations and relative paths for binaries, libraries, and commands as follows

```
src
├── etc
└── usr
    ├── bin
    │   ├── cubex
    │   └── cx -> cubex
    ├── lib
    │   └── cubex
    │       ├── commands
    │       └── common
    └── share
        └── cubex
            ├── help.txt
            └── version.txt
```

It is packages using nfpm with only version tags that triggers build and publish to releases. 
The version tag with words (ie. v0.10.28-testing.1) becomes pre-release and others (ie. v0.10.20) becomes latest.