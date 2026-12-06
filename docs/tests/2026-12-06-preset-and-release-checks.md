# Preset and release checks

Source baseline before the 2.2.30 migration: `9a3b58841a99406c88414a0a176c46c328e76942`.

## AUD-01, CNT-02, BLD-03

The Windows x64 pad check passed for CC 120 and CC 123, including other-channel messages and the release of a captured pad. Bash syntax passed. The manifest guard accepted the matching release and refused independent changes to the name, UID, version and binary path.

The combined source tree was not retested in the MPC application for this publication. These results apply to the individual checks and artifacts described above.
