# Joint Bob releases

Public installation packages and checksums for Joint Bob. No GitHub account or update token is required.

[Download the latest release](https://github.com/germanilia/joint-bob-releases/releases/latest)

## Install

Run on macOS or Ubuntu as the user who runs Joint Bob:

```bash
installer="$(mktemp)"
curl -fsSL https://raw.githubusercontent.com/germanilia/joint-bob-releases/main/install.sh -o "$installer" && bash "$installer"
rm -f "$installer"
```

The installer verifies the release archive's SHA-256 checksum before installation and uses Joint Bob's transactional installer.

To install a specific version, set `JOINT_BOB_REF` to its release tag (for example `v2.376.6`) and `JOINT_BOB_ARCHIVE_SHA256` to the checksum published with that release.

## Repository contents

This repository contains release packages, checksums, this README, and the standalone installer. Development source and Git history are maintained separately in a private repository. Published packages include the application code required to run Joint Bob.

Release tags refer to this repository's independent history. The `.joint-bob-release` marker inside each package identifies its actual build commit.
