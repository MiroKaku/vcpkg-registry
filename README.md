# Vcpkg registry for [Veil](https://github.com/MiroKaku/Musa.Veil)

Veil is a Windows native API header library providing declarations for undocumented NT kernel and user-mode APIs.

## Install

### Option A: Registry

In [manifest mode](https://learn.microsoft.com/en-us/vcpkg/consume/manifest-mode), this repository can be used as a custom registry with [versioning](https://learn.microsoft.com/en-us/vcpkg/users/versioning) support.

#### 1. Add registry

Add this repository to `vcpkg-configuration.json` as a git [registry](https://learn.microsoft.com/en-us/vcpkg/consume/git-registries):

```json
{
  "registries": [
    {
      "kind": "git",
      "repository": "https://github.com/MiroKaku/vcpkg-registry",
      "baseline": "!!!SEE BELOW!!!",
      "packages": [ "veil" ]
    }
  ]
}
```

**The baseline must be a git commit SHA from this repository.** To get the latest:

```bash
git ls-remote https://github.com/MiroKaku/vcpkg-registry main
```

Copy the 40-character hash as the baseline string.

#### 2. Add dependency

Add veil to `vcpkg.json` as a dependency:

```json
{
  "dependencies": [
    "veil"
  ]
}
```

### Option B: Overlay

If you prefer vcpkg classic mode without manifests, clone this repository and pass a [port overlay](https://learn.microsoft.com/en-us/vcpkg/concepts/overlay-ports):

```bash
vcpkg install veil --overlay-ports=/path/to/vcpkg-registry/ports/veil
```

## Usage

Veil is header-only. In your CMakeLists.txt:

```cmake
find_path(VEIL_INCLUDE_DIRS "Veil.h")
target_include_directories(main PRIVATE ${VEIL_INCLUDE_DIRS})
```

Then include in your source:

```c
#include <Veil.h>
```

## New version

To add a new [tagged version](https://github.com/MiroKaku/Musa.Veil/tags):

1. Update `ports/veil/vcpkg.json`
   - Set `"version"` to the new version number
2. Update `ports/veil/portfile.cmake`
   - Update `SHA512` — set to `0`, run `vcpkg install veil --overlay-ports=./ports/veil`, then copy the correct hash from the error message
3. Commit changes
   ```bash
   git add ports/
   git commit -m "Update veil to <version>"
   ```
4. Update `versions/v-/veil.json`
   - Prepend a new entry with `"version"` and `"git-tree"` set to the output of:
     ```bash
     git rev-parse HEAD:ports/veil
     ```
5. Update `versions/baseline.json`
   - Set `"baseline"` to the new version number
6. Amend the commit
   ```bash
   git add versions/
   git commit --amend --no-edit
   ```

## License

[MIT](https://github.com/MiroKaku/Musa.Veil/blob/main/LICENSE)
