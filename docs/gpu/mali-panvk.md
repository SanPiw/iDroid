# A Mali below the floor through Mesa's PanVK

Some Mali drivers are below metal2vulkan's floor and draw on the CPU. The Mali-G610 MC4 of the
Dimensity 7200 Ultra (MT6886; Redmi Note 13 Pro+ 5G, Android 15, Linux 5.15) is one; the probe
says:

```
metal2vulkan-runtime refused it (Mali-G610 MC4: the device is below the runtime's floor: it lacks
VK_EXT_robustness2; VkPhysicalDeviceFeatures.shaderInt64;
VkPhysicalDeviceRobustness2FeaturesEXT.nullDescriptor; VkPhysicalDeviceFeatures.logicOp;
VkPhysicalDeviceFeatures.dualSrcBlend)
```

`nullDescriptor` has a guarded fallback (`gpu/patches/metal2vulkan`), but `shaderInt64` has none: a
buffer's address is its device address, which the translator's shaders compute with in 64 bits. So
the device's own driver cannot take this GPU, and the way left is another driver, loaded as the
Adreno 740's Turnip is ([adreno-740-turnip.md](adreno-740-turnip.md), "How Turnip is loaded").

## What the package does

Where the package carries `libvulkan_panfrost.so` (Mesa's PanVK, built for Android) with the
shim, `Gpu.java` tries it after the device's own driver and before Turnip:

```
gpu-host --env IDROID_VULKAN_DRIVER_NAME=libvulkan_panfrost.so --driver DIR
```

`libidroid_vulkan.so` (`gpu/host/vulkan_shim.c`) then has libadrenotools load that file in place of
the vendor's driver. The driver that took the device is recorded in `files/gpu-driver`, as before.

## Where PanVK comes from

The package's PanVK is built by `.github/workflows/apk.yml` (the `panvk` job, on Linux, as the
driver's own README builds it) from `PANVK_REPO` at the tag `PANVK_REF`, a port of Mesa's PanVK to
Android's kbase (`/dev/mali0`, no root, no custom kernel). The job keeps its zip (`meta.json`,
`libvulkan_panfrost.so`, `NOTICE.txt`) per pin; the build job unpacks it and hands it to the
driver build:

```sh
PANVK=/path/to/libvulkan_panfrost.so PANVK_NOTICES=/path/to/NOTICE.txt scripts/build-gpu.sh driver
```

`PANVK_NOTICES` holds the Mesa it was built from and the copyright notices and terms of what is
built into it; `LICENSES.txt` (and the app's notices) carry them. `scripts/build-apk.sh` packs
every `.so` in `build/gpu/driver`. A new PanVK is a new `PANVK_REF`.

## What is not known

- **The G610 is untested by the driver's author.** Its README lists the Mali-G610 among the
  command-stream GPUs it supports (Valhall v10), tested on the G720, G925 and G1-Ultra and on a
  G615, and says of the G610, G710 and G715 that they are untested.
- **The floor, on this GPU.** The driver's sources set `shaderInt64`, `logicOp`, `dualSrcBlend`
  and (for v9 and later) `nullDescriptor`, and the G610 has `VK_EXT_robustness2` there, which are
  the five things the device's own driver lacks. That metal2vulkan's whole floor holds, and that
  iOS then draws right, is not tested: `gpu-probe.log` lists what is lacking, if anything.
- **The kernel driver, if it does not open.** A PanVK that cannot open `/dev/mali0` finds no
  physical device ("the loader lists no physical device" in `gpu-probe.log`) and the app goes on
  to the next driver, then the CPU. `PANVK_DEBUG=startup` (`--env PANVK_DEBUG=startup`, in
  `gpu-host.args`) logs why the driver could not create the device.

## Testing

On the device, Settings → Share logs after a boot, then read `gpu-probe.log` and `gpu-host.log`:
`libidroid_vulkan: the driver .../libvulkan_panfrost.so` means the shim loaded it; a line
`gpu-host: listening on ...` means the library took the device.
