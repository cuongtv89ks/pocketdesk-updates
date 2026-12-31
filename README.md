# Pocket Desk updates

Signed system updates for Pocket Desk, and nothing else: no source.

- `<variant>.json` names the newest bundle of a variant (`dev`, `prod`): version, size, sha256.
- Each bundle is the asset of the release `<variant>-<version>`.

A Pocket Desk looks here about once an hour, downloads a newer bundle, checks its size and sha256, and installs it only when its owner says so. RAUC refuses a bundle whose signature is not ours.
