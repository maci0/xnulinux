# Hosts without pointer authentication

`fki.ko` with `soft_pac=1` runs macOS on arm64 CPUs without `FEAT_PAuth`. It is experimental. Tested on one host, a
Radxa Dragon Q6A (QCS6490: 4× Cortex-A55 + 4× Cortex-A78, ARMv8.2, Adreno 643L GPU, 12 GB of RAM, Linux 7.0) with macOS
27.2 and 27.3 on an SD card. Four of its CPUs (the Cortex-A78 cluster) and 8400 MB are the hosted system's. ssh answers
21 seconds after the start and the Dock is up within a minute; the first login takes about twenty minutes, most of it
for rendering icons.

![The desktop of macOS 27.3 on a host without pointer authentication](images/software-pac-desktop.jpg)

![Chess on the same host, drawn by the CPU](images/software-pac-chess.jpg)

![Blender 5.3 on the same host, drawn by the CPU](images/software-pac-blender.jpg)

![Music on the same host, with Apple's FairPlay driver](images/software-pac-music.jpg)

![Native ARM64 Steam for macOS running on Adreno 643L via Venus](images/software-pac-steam.jpg)

macOS itself still reports `hw.optional.arm.FEAT_PAuth: 1`.

Pointers stay unsigned everywhere, so **this mode has none of arm64e's protection** against forged pointers. Do not run
it where that protection matters.

## Hardware GPU acceleration (Adreno 643L via Venus / Turnip)

On boards with a Vulkan-capable GPU (tested on the QCS6490's Adreno 643L with Mesa Turnip), `xnudrmd` forwards macOS
Metal through `metal2vulkan` -> Darwin Venus (`libvulkan_virtio.dylib`) -> `XnuDrm.kext` -> `virglrenderer` Venus ->
host Turnip:

1. Build `virglrenderer` with `WORKER=thread bash tools/dgx-spark/gpu/build-virglrenderer.sh`. `WORKER=thread` keeps all
   macOS GPU contexts in one render server (~150 MB RSS instead of gigabytes across per-process workers). The Turnip
   patches in `gpu/venus/virglrenderer-patches/` handle:
   - `0003-vkr-arm64-cached-host-visible.patch`: promotes Turnip's uncached write-combined `HOST_VISIBLE` allocations to
     cached `HOST_COHERENT | HOST_CACHED` so ARM64 cache attributes match `XnuDrm`'s cacheable mappings.
   - `0004-vkr-dmabuf-host-pointer-import.patch`: bridges `VK_EXT_external_memory_host` through Turnip's
     `VK_EXT_external_memory_dma_buf` so guest `IOSurface`s render zero-copy in place (`_iosurfaceInPlace = YES`).
   - `0005-vkr-turnip-perf-raster-order-and-private-mem.patch`: hides `VK_{EXT,ARM}_rasterization_order_attachment_access`
     on Turnip (preventing `metal2vulkan` from forcing Adreno GRAS `single_prim_mode` / `FLUSH_PER_OVERLAP` on every
     normal 3D draw, ~2× faster rasterization) and keeps `DEVICE_LOCAL` on spoofed memory type 1 so
     `MTLStorageModePrivate` textures/buffers allocate in fast un-snooped WC memory (`type 0`) without DMA-BUF export.
2. `fki-ko/fki_hostcall.c` exports `XNU_HOSTCALL_FOREIGN` guest pages as real Linux `dma-buf`s and pins `VM_PFNMAP`
   `dma-buf` mappings via `dma_buf_attach()` so the host DRM shrinker (`msm`) cannot evict pages while macOS still maps
   them.
3. On hosts with less than 6 GiB of Linux RAM, `xnudrmd` defaults `VKR_HEAP_MEMORY_PERCENT=25` so `metal2vulkan` uses
   its small-heap allocator (keeping desktop GEM residency around ~100–260 MB instead of exhausting host RAM).

### Side-by-side 3D benchmark (Radxa Dragon Q6A, Adreno 643L)

Identical 1280×800 RGBA8 + Depth32F scene (58,496 triangles: torus knot, 8 spheres, procedural checkerboard floor,
3-point Blinn-Phong + rim lighting + fog; pixel diff between native Vulkan and hosted Metal: `mean=0.0000/255, max=1`):

![3D benchmark: Native Linux Vulkan vs Hosted macOS 27.3 Metal on Adreno 643L](images/adreno-3d-benchmark.png)

| Workload | Lavapipe CPU (macOS) | Adreno 643L Venus (macOS) | Native Linux Vulkan (Turnip) |
|---|---|---|---|
| 3D scene (1280×800, 58.5K tris, 6× pipelined, fast-pow) | — | **871.3 fps** (1.15 ms, 50.97 MTri/s) | **1002.8 fps** (1.00 ms, 58.66 MTri/s) |
| 3D scene (1280×800, 58.5K tris, 6× pipelined, original `pow()`) | — | **677.7–734.9 fps** (1.36–1.48 ms, 39.6–43.0 MTri/s) | — |
| 3D scene (1280×800, 58.5K tris, sync 1×) | 13.25 fps (75.5 ms, 138.7 ms CPU/frame) | **283.9 fps** (3.52 ms, 1.98 ms CPU/frame*) | **782.0 fps** (1.28 ms, 0.23 ms CPU/frame) |
| Metal shader suite (`fill`, 1280×800) | 2899 ms (5.56 s guest CPU) | **663 ms** (**0.66 s** guest CPU, −88.1%) | — |
| Mission Control 4× (`WindowServer`) | 4–6 fps, 97–346 ms wait (+15.13 s CPU) | **58 fps**, **5.7 ms** wait (+5.58 s CPU) | — |

\* With `VN_BUSY_WAIT_US=0` (disabling Venus's userspace spin before sleeping; default `VN_BUSY_WAIT_US=25` uses 3.68 ms CPU/frame).
Pipelined hosted Metal uses `MTLStorageModePrivate` color/vertex/index resources and `MTLStorageModeMemoryless` depth;
both shaders render pixel-identically to native Vulkan (`mean=0.0000/255, max=1`, 0 pixels `> 1`). With 8 render passes
per command buffer, pure hosted GPU throughput reaches **906.0 fps** (`1.10 ms/pass`, **90.3%** of pipelined native
Turnip).

## Host and hypervisor overhead reductions

- **Lazy world-MM/TLS/FP switches (`fki-ko`, `xnu-ko`):** fast non-blocking upcalls (`IPI`, `NET_RECV`, unchanged
  `INPUT_READ`, `DISK_START`, `WALLCLOCK`, `CHAN`, `SHM`, `USER_PAC_*`) skip `TO_LINUX_MM`/`TO_XNU_MM` (`2× tlbi
  vmalle1`), `d8`–`d15`, and `TPIDR_EL0`/`TPIDRRO_EL0` save/restore; under `soft_pac=1`, `xnu_world_upcall` also skips
  no-op `fki_pac_swap`.
- **Hardirq fast path in `fki_yield()`:** takes pending Linux hardirqs on the Linux stack with preemption and softirqs
  disabled, avoiding `TO_LINUX_MM`/`TO_XNU_MM` and `fki_fpsimd_forget()` whenever neither a softirq nor a reschedule is
  pending afterward.
- **Dirty-frame framebuffer dumps and tmpfs host files:** `xnu-fb` checks `fb_ctl->frame_seq` before writing 4 MiB
  (dropping idle `xnu-fb` CPU from 1.4% to 0.0%); placing `fb_dump`, `input_in`, and `keystore` on `/dev/shm` and
  pinning `qemu-nbd` and `xnudrmd` to the Linux Cortex-A55 cluster eliminates SD-card and CPU contention with XNU.

## Native ARM64 Steam, 3D Games, and NxNative

- **Steam (`Steam.app`):** Valve's public `steam.dmg` installer stub is x86_64-only, while the current macOS Steam
  client and its Chromium Embedded Framework (`Steam Helper`) are Universal (`arm64` + `x86_64`) and signed by Valve
  (`MXGJJ98X76`). Extracting `SteamMacBootstrapper.tar.gz` from the `appdmg_osx` package in Valve's official
  `steam_client_osx` manifest installs the native ARM64 `Steam.app` directly into `/Applications` without Rosetta 2;
  its GPU process renders through `libvulkan_virtio.dylib` on the Adreno 643L.
- **SuperTuxKart 1.5 (`SuperTuxKart.app`):** runs live 8-kart 3D races (Gran Paradiso Island, `1280×671` windowed) via
  Vulkan → MoltenVK → Metal → `metal2vulkan` → Venus → Turnip Adreno 643L at **83.9 fps average** over 2,402 frames
  (`50.5 fps` on cold shader compile).
- **NxNative (`NxNative.app`):** launches cleanly in native SwiftUI on Adreno 643L and unpacks its bundled build
  scripts (`gui-v1.0.202612261233`); building Switch / Switch 2 dumps locally requires full Xcode 27+ with
  `MetalToolchain` and sufficient disk space, while pre-built `.app` bundles can be added and launched directly.

![SuperTuxKart 1.5 running at 83.9 fps on Adreno 643L](images/software-pac-supertuxkart.jpg)

![Steam for macOS (native ARM64) on Adreno 643L](images/software-pac-steam.jpg)

![NxNative macOS GUI running on Adreno 643L](images/software-pac-nxnative.jpg)

## Setup

1. Load `fki.ko` with `soft_pac=1`.
2. Run `scripts/pac-keep.py` in the hosted macOS, or give it the mounted Preboot volume of the system disk, and add the
   `linux64_pac_keep=...` it prints to `xnu.ko`'s `bootargs`. Its addresses belong to one macOS build.

## What happens to the PAC instructions

The hints (`PACIBSP`, `AUTIBSP`, ...) execute as NOPs on such a CPU. Every other PAC instruction is undefined there:

| Code | Its PAC instructions |
|---|---|
| kernel collection | `xnu.ko` writes their plain equivalents (`BLRAA` to `BLR`, ...) before XNU starts. `PACGA` becomes `CRC32CX`: XNU's thread state hash needs a value that depends on its input, but this one can be forged. |
| the kernel's corecrypto | stays as Apple signed it, because its self-test hashes it. `fki.ko` emulates each instruction where it traps. |
| main executables | rewritten when a page is read from disk (patch 0028) |
| all other user code | the first trap in 4 KB of code rewrites that code (patch 0031): in the shared cache in place, in any other library in a copy that all its processes share, so that its file reads as before (`tests/hosted/library-file-unchanged.sh`). `PACGA` gives 0. |
| the user's libcorecrypto | traps until `cc_fips_test` has passed at boot, then as other user code. `linux64_pac_keep=` names its unslid addresses in the shared cache; without this boot-arg the code of the row above is never rewritten and traps every time. |

## What else macOS expects of its CPU

macOS is built for the M1, an ARMv8.5 CPU.

- **Instructions.** SHA3, SHA512, FCMA, FHM, FJCVTZS, FRINTTS and FLAGM are emulated in the user's code (patch 0032).
  In the kernel `xnu.ko` emulates SHA3 and SHA512 with the same code: Apple's `FairPlayIOKit` kext uses `EOR3` without
  asking the CPU, 131,072 times when it starts. Without that kext `fairplayd` exits, and Music waits for it forever.
- **16-byte loads in one piece (`FEAT_LSE2`).** `objc_msgSend` reads a cache entry, the method's name and its address, with
  one `LDP`. On a CPU without `FEAT_LSE2` the name can come with an address that is still 0, and the program jumps to 0.
  Patch 0031 rewrites the four lookup functions to look again (`tests/hosted/objc-cache-race.m`). A CPU with PAC and without
  `FEAT_LSE2` has the same race, and this rewriting does not run there. Other code that relies on such loads is not
  looked for.
- **Real-time memory.** Mappings with the real-time cache mode were device memory, on which unaligned accesses and
  `DC ZVA` fault. They are normal memory now (patch 0036). This applies to every host.

## Limitations

- The rewriting changes the shared cache's pages in the page cache, not on the disk. A program that reads the cache's file
  after its code has run can get the rewritten bytes.
- When a process crashes, XNU does not compare its code with the signature (patch 0031): rewritten code differs, and every
  crash report blamed corrupted memory. A real corruption of code is not reported either.
