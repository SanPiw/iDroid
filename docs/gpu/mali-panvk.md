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

PanVK is not built here: build it elsewhere for Android and hand the file to the build,

```sh
PANVK=/path/to/libvulkan_panfrost.so PANVK_NOTICES=/path/to/notices.txt scripts/build-gpu.sh driver
```

`PANVK_NOTICES` holds the Mesa it was built from and the copyright notices and terms of what is
built into it; `LICENSES.txt` (and the app's notices) carry them. `scripts/build-apk.sh` packs
every `.so` in `build/gpu/driver`.

## What is not known

- **The kernel driver.** Upstream PanVK talks to the kernel through DRM (panfrost, panthor). An
  Android phone's Mali is driven by ARM's `kbase` (`/dev/mali0`). A PanVK that cannot open
  `/dev/mali0` finds no physical device ("the loader lists no physical device" in
  `gpu-probe.log`) and the app goes on to the next driver, then the CPU.
- **The floor.** That the driver, once it opens the GPU, has `shaderInt64`, `logicOp`,
  `dualSrcBlend` and the rest of metal2vulkan's floor is untested on this device. `gpu-probe.log`
  lists what it lacks, if anything.

## Testing

On the device, Settings → Share logs after a boot, then read `gpu-probe.log` and `gpu-host.log`:
`libidroid_vulkan: the driver .../libvulkan_panfrost.so` means the shim loaded it; a line
`gpu-host: listening on ...` means the library took the device.
