# Batool PDF updates

This repository publishes updates for the Batool PDF reader for Windows.

- `stable/update.json` is the update description, and `stable/update.json.minisig` is its signature.
  The reader checks both against the update key built into it and ignores anything that fails the
  check.
- The setups are attached to this repository's releases. The description names each setup with its
  size and SHA-256, and the reader also checks the setup's Authenticode signature before it
  installs anything.

The reader reads these files only from its built-in address. This repository holds no source code.
