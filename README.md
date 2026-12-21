# Native Userbot Builder

Public GitHub Actions builder for the private `Omni16/source-userbot-news` C/C++ project.

The workflow follows the RYU builder layout:

1. The public builder receives build inputs through `workflow_dispatch`.
2. It authenticates with `PRIVATE_REPO_KEY`.
3. It clones the selected ref from the private source repository.
4. It configures and builds with CMake/Ninja.
5. It builds and runs CTest independently on `ubuntu-latest` (x86_64) and `ubuntu-24.04-arm` (arm64).
6. It packages each architecture's tested native outputs separately and publishes a checksum.

## Required repository secret

Add `PRIVATE_REPO_KEY` to this repository. It must contain the base64-encoded private SSH key whose public key is configured as a read-only deploy key on `Omni16/source-userbot-news`.

Generate the value without putting the key in the repository:

```sh
base64 -w0 ~/.ssh/id_frost
```

The workflow never prints the key and does not package the source tree.

## Manual build

Open **Actions → Native Userbot Builder → Run workflow**, then select:

- `source_ref`: private source branch or tag;
- `build_type`: `Release` or `Debug`;
- `compiler`: `gcc` or `clang`;
- `sanitizer`: `none`, `undefined`, `address`, or `all`;
- `create_release`: whether to create a release in this public builder repository;
- `release_tag`: tag used when a release is requested.

Each architecture-specific artifact contains the tested native binaries, `build-manifest.json`, and a SHA-256 checksum. Artifact names include `x86_64` or `arm64`; the manifest records both the architecture and runner label.
