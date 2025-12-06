# C Setup

## Getting Started

If you're using vscode, go into your `settings.json` and add this line if it doesn't exist already:
```json
"cmake.configureSettings": {
  "CMAKE_TOOLCHAIN_FILE": "${workspaceFolder}/vcpkg/scripts/buildsystems/vcpkg.cmake"
},
```

### Add vcpkg to Root
- `git clone https://github.com/microsoft/vcpkg.git`

### Install Packages
- `cd vcpkg`
- `./bootstrap-vcpkg.sh`
- `./vcpkg install`

### Build and Run
- `make`
