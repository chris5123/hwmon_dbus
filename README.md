# HWMON DBus Service

A Linux-based hardware monitoring service that exposes sensor data via DBus.
The service is built as a shared library (libhwmoncore.so) and a DBus daemon (hwmon_dbus) running under systemd.

## Requirements
- Linux (systemd-based distribution)
- GCC toolchain
- Meson + Ninja
- DBus development libraries
- Root privileges for installation and service management

## Build & Installation
We use [Meson](https://mesonbuild.com) to generate Ninja files, which we then use to compile and install.  
```
meson setup <builddir>
meson compile -C <builddir>
```

## System Installation
Once we have compiled everything, we can install it using:  
```
sudo meson install -C <builddir>
```

### 2. Reload systemd
Reload systemd to apply service changes:  
```
sudo systemctl daemon-reload
```

### 3. Enable and Start Service
Enable the service to start at boot and start it immediately:  
```
sudo systemctl enable --now hwmon
```

### 4. Verify Service Status
Check that the service is running correctly:  
```
sudo systemctl status hwmon
```

## Execution / Testing
When run for development or debugging, make sure the shared library is in `LD_LIBRARY_PATH`  
```
cd <builddir>
LD_LIBRARY_PATH=. ./hwmon_dbus
```

## Run for Development or Debugging
Run the daemon when installed:  
```
hwmon_dbus
```

## About
- `libhwmoncore.so` contains the hardware monitoring core logic.
- `hwmon_dbus` exposes sensor data through DBus interfaces.
- The service is designed to run as a background daemon managed by systemd.

## Platform Support
Linux: supported

## Reference
- Linux systemd service architecture
- DBus IPC mechanism
- HWMON subsystem


## Screenshots

<p float="left">
  <img src="hwmon_temp.png" width="800" />
</p>
