# Building Sysexts for TrueNAS SCALE: A Community Guide

A practical guide for building, shipping, and maintaining systemd-sysext packages on TrueNAS SCALE. Based on what the TrueNAS sysext community has learned so far.

> **Note:** TrueNAS does not publish official documentation for building custom sysexts. This guide fills that gap with community-sourced knowledge. For official TrueNAS documentation on related topics, see:
> - [Developer Mode (Unsupported)](https://www.truenas.com/docs/scale/scaletutorials/systemsettings/advanced/developermode/) -- covers `systemd-sysext unmerge` and enabling dev tools
> - [Managing Init/Shutdown Scripts](https://www.truenas.com/docs/scale/scaletutorials/systemsettings/advanced/manageinitshutdownscale/) -- covers the PREINIT/POSTINIT mechanism via the TrueNAS UI
> - [TrueNAS SCALE Documentation Hub](https://www.truenas.com/docs/scale/) -- the main documentation site
>
> For background on the `systemd-sysext` mechanism itself, see the [systemd-sysext man page](https://www.freedesktop.org/software/systemd/man/latest/systemd-sysext.html).

## Who this is for

Anyone building a sysext for TrueNAS SCALE -- whether it's an NVIDIA driver, an AI accelerator, or any other out-of-tree kernel module or userspace component. This guide covers the TrueNAS-specific quirks that differ from standard systemd-sysext usage on other Linux distributions.

## TrueNAS sysext fundamentals

### The activation path

TrueNAS does not use the standard `systemd-sysext merge` path (`/var/lib/extensions/`). The working pattern is:

1. Keep `<name>.raw` on a ZFS data pool, e.g. `/mnt/<pool>/.config/<your-project>/<name>.raw`
2. Symlink it into a directory `systemd-sysext` scans -- either `/etc/extensions/<name>.raw` (persistent) or `/run/extensions/<name>.raw` (tmpfs)
3. `systemd-sysext refresh`
4. `ldconfig`

TrueNAS's own sysexts live in `/usr/share/truenas/sysext-extensions/` instead. Only a sysext that replaces one of those needs to go there (see [Replacing a stock sysext](#replacing-a-stock-sysext-the-usr-swap)).

Both `/etc/extensions/` and `/run/extensions/` are scanned by `systemd-sysext`, and projects in this org use both. nvidia-mig-support symlinks into `/etc/extensions/`; hailo8-support, coral-pcie-support, memryx-mx3-support, cli-tools and prometheus-exporters symlink into `/run/extensions/`. The two differ in how long the symlink lasts, and the difference matters more than it first appears -- see [Search-path persistence: reboots vs updates](#search-path-persistence-reboots-vs-updates) below.

### Search-path persistence: reboots vs updates

The three locations involved in activation persist very differently, and the differences are TrueNAS-specific. Getting this wrong produces a sysext that works for months and then silently disappears the first time TrueNAS updates.

- **`/usr/share/truenas/sysext-extensions/`** is not a `systemd-sysext` search path at all. It is just a storage location on the boot pool's `/usr` dataset. `/usr` is replaced wholesale on every TrueNAS update (the new boot environment is a fresh clone), so anything stored here is gone after an update. TrueNAS's own nvidia sysext stores its `.raw` here and symlinks it into a real search path at runtime.
- **`/run/extensions/`** is tmpfs. It is cleared on every reboot, so a symlink here must be recreated on each boot. That looks like a drawback but is actually the safer default: because you are forced to recreate it every boot, an update can never leave you with a stale or missing activation.
- **`/etc/extensions/`** is on a persistent ZFS dataset, so a symlink here survives reboots. It does **not** survive a TrueNAS update. The installer does not clone the `etc` dataset from the old boot environment; it creates a brand-new `etc` dataset, populates it from the new rootfs, and carries over only `etc/hostid` and `etc/machine-id` from the old `/etc`. In [truenas/scale-build](https://github.com/truenas/scale-build), `truenas_install/fhs.py` marks `etc` with `snap` but not `clone` (only `audit`, `data`, `home`, `root`, and `var/log` are cloned), and the update-path rsync in `truenas_install/__main__.py` pulls just `etc/hostid` and `etc/machine-id` out of the old `/etc` (it copies a few `var/lib` paths too, but nothing else under `/etc`). Any symlink you placed in `/etc/extensions/` is silently destroyed by an update.

The practical consequence: **do not rely on any activation symlink surviving an update, regardless of which search path you use.** Every sysext needs a boot-time (PREINIT) step that re-establishes its activation, because the update wipes either the `.raw` (if it was in `/usr`), the symlink (if it was in `/etc/extensions/`), or the whole tmpfs (if it was in `/run/extensions/`). The `/etc/extensions/` case is the easiest to get wrong: a symlink that nothing recreates works across every reboot and then vanishes the first time TrueNAS updates, which is invisible until an unrelated update triggers it.

### The extension-release file

Every sysext must include `usr/lib/extension-release.d/extension-release.<name>`. TrueNAS's own NVIDIA sysext uses `ID=_any`, which allows the sysext to merge regardless of OS version. This is the recommended approach for community sysexts.

### Read-only filesystem constraints

| Path | Writable? | Notes |
|------|-----------|-------|
| `/usr` | No (ZFS readonly) | Temporarily unlockable via `zfs set readonly=off` |
| `/lib` | No | Symlink to `/usr/lib`, on its own readonly ZFS dataset |
| `/lib/modules` | No | Part of the `/lib` dataset |
| `/lib/firmware` | No | Part of the `/lib` dataset |
| `/etc/extensions` | Yes | Symlinks here are picked up by `systemd-sysext`. Survives reboots, but the dataset is recreated fresh on TrueNAS updates (see [Search-path persistence](#search-path-persistence-reboots-vs-updates)) |
| `/run/extensions` | Yes (tmpfs) | Cleared on reboot |
| `/mnt/<pool>` | Yes | ZFS data pools, persistent across updates |

Key implications:

- **Firmware** must go inside the sysext image (merged into `/usr/lib/firmware/` via overlayfs), not placed directly at `/lib/firmware/`.
- **`depmod`** cannot write to `/lib/modules`. If your sysext ships kernel modules that need `modprobe`, you must ship a combined `modules.dep` inside the sysext (see [Kernel module considerations](#kernel-module-considerations)). Alternatively, load modules via `insmod` with absolute paths, which bypasses `modules.dep` entirely.
- **Install scripts** that place files in `/usr` must temporarily unlock the ZFS dataset and re-lock it on exit. Always use a `trap` to restore readonly on exit/signal.

### What sysexts can overlay

Sysexts can only overlay `/usr`. If a driver installer places files in `/etc` (OpenCL vendor configs, Vulkan ICD files, container toolkit configs, systemd units), those files must be remapped into `/usr` paths:

| Original path | Sysext path |
|---------------|-------------|
| `/etc/OpenCL/vendors/` | `/usr/share/OpenCL/vendors/` |
| `/etc/vulkan/icd.d/` | `/usr/share/vulkan/icd.d/` |
| `/etc/nvidia-container-runtime/` | `/usr/share/nvidia-container-runtime/` |
| `/etc/systemd/system/` | `/usr/lib/systemd/system/` |

## Building sysexts

### Extracting kernel headers from TrueNAS

Most sysexts need to compile kernel modules against TrueNAS's kernel headers. The headers are embedded in a double-nested squashfs inside the TrueNAS ISO or `.update` file:

```
TrueNAS ISO / .update file
  -> TrueNAS-SCALE.update (outer squashfs; named TrueNAS.update from 26 on)
    -> rootfs.squashfs (inner squashfs)
      -> usr/src/linux-headers-*
      -> usr/lib/modules/*/
```

Look for either outer name: a build that only knows `TrueNAS-SCALE.update` finds nothing in a 26 or 27 image. Extract them with `unsquashfs` (twice), then compile your module against the extracted headers. This is much faster than rebuilding TrueNAS from source. For a detailed walkthrough of the full `scale-build` approach (which this method replaces), see the [HomeLabProject blog post on building NVIDIA vGPU driver extensions](https://www.homelabproject.cc/posts/truenas/truenas-build-nvidia-vgpu-driver-extensions-systemd-sysext/) and the [CodeZ.one guide on adding drivers to TrueNAS](https://www.codez.one/adding-your-driver-to-truenas/).

**Watch out for kernel version naming.** TrueNAS uses non-standard header package names (e.g., `linux-headers-truenas-production-amd64`) that differ from the actual kernel release string (e.g., `6.12.33-production+truenas`). Always verify the real kernel version from `include/config/kernel.release` or the `/lib/modules/` directory names inside the extracted rootfs. Prefer the "production" variant over "debug" when both exist.

### Assembling the sysext image

Two approaches work well depending on complexity:

**Known-path assembly** (recommended for simple drivers): Your build script explicitly places each file at its expected path in a staging directory, then runs `mksquashfs`. This is auditable and predictable.

**Filesystem-diff assembly** (recommended for complex installers like NVIDIA): Take a snapshot of `/usr` and `/etc` before running the installer, take another snapshot after, and diff to find all new files. This is more robust when the installer produces many files that vary across versions. The diff approach avoids maintaining a file list that goes stale.

Whichever approach you use:

```bash
# Create the sysext image
mksquashfs staging/ output.raw -comp zstd -all-root

# Or use gzip to match TrueNAS's own convention
mksquashfs staging/ output.raw -comp gzip -all-root
```

The `-all-root` flag prevents your build user's UID from leaking into the squashfs.

### Kernel module considerations

**The modules.dep problem.** When a sysext containing kernel modules is merged, the overlayfs replaces the *entire* `/usr/lib/modules/<kver>/` directory -- including `modules.dep`, `modules.alias`, and other index files. If your sysext ships only your driver's modules and module index, `modprobe` will no longer find *any* of the base system's kernel modules. This breaks Docker networking, iptables, NFS, and other critical subsystems.

Two solutions:

1. **Ship a combined modules.dep.** Extract the base system's full module tree (from the TrueNAS rootfs squashfs or the `linux-image` deb), copy your compiled `.ko` files into it, run `depmod` against the merged tree, and include the resulting index files in your sysext. This is the recommended approach when your module will be loaded via `modprobe`.

2. **Use `insmod` instead of `modprobe`.** If your sysext adds a single module with no in-tree dependencies, you can skip `modules.dep` entirely and load via `insmod /path/to/module.ko`. This is simpler but only works for standalone modules. Note that `insmod` does no dependency resolution -- that is exactly what the overlayed-away `modules.dep` used to provide. So if your stack has more than one module, you must load them in dependency order by hand: coral-pcie-support loads `gasket.ko` before `apex.ko` because `apex` depends on symbols `gasket` exports, and loading them out of order fails with unresolved-symbol errors.

### CI runner selection

TrueNAS is based on Debian. The kernel modules you compile must be linked against a compatible GLIBC. When building on GitHub Actions:

- TrueNAS based on Debian Bookworm: use `ubuntu-22.04`
- TrueNAS based on Debian Trixie: use `ubuntu-24.04`

Older trains published a GITMANIFEST next to each ISO, which named the Debian release, so a build could map it to a runner. TrueNAS 27 publishes none, and neither do preview (BETA/RC) ISOs. The org repos that compile kernel modules (hailo8-support, coral-pcie-support, memryx-mx3-support) therefore pin a runner per train in `.github/tracked-versions.json`, and adding a train means choosing its runner. A runner hard-coded in the workflow instead will silently break when TrueNAS rebases to a new Debian -- unless the runner choice is driven by a build requirement rather than the target's Debian base. nvidia-driver-support always builds on Ubuntu 24.04 (the CI runner, and an `ubuntu:24.04` container on the user's host) because its build needs GCC 14 regardless of the target kernel.

### Compiler compatibility

Newer TrueNAS kernels may use build flags that older GCC versions don't support (e.g., `-fmin-function-alignment=16` requires GCC 14, `-ftrivial-auto-var-init=zero` requires GCC 12+). If the default compiler on your build environment doesn't support the required flags, install a newer GCC and specify it explicitly (e.g., `CC=gcc-14`).

## Installing sysexts on TrueNAS

### Install script best practices

A good install script should:

1. **Auto-detect the TrueNAS version** via `midclt call system.info | python3 -c 'import sys, json; print(json.load(sys.stdin)["version"])'` (python3 ships with TrueNAS SCALE; `jq` does not, so prefer python3 for JSON parsing)
2. **Find the matching release** from your project's releases
3. **Download and verify** the sysext (SHA256 checksum at minimum)
4. **Handle the ZFS readonly dance** with a cleanup trap. Trap on `EXIT INT TERM`, not just `EXIT`: a Ctrl-C or SIGTERM between unlocking and re-locking otherwise leaves `/usr` writable until the next reboot, which can corrupt a TrueNAS update or let a later write land on the live root. Validate the dataset name before acting on it, so a failed lookup never becomes `zfs set readonly=off ""`. Gate the re-lock on a flag so the trap is a no-op when `/usr` was never unlocked:
   ```bash
   USR_DATASET="$(zfs list -H -o name /usr)"
   [ -n "$USR_DATASET" ] || { echo "could not resolve the /usr ZFS dataset" >&2; exit 1; }
   usr_was_writable=0
   cleanup() { [ "$usr_was_writable" = 1 ] && zfs set readonly=on "$USR_DATASET" 2>/dev/null; }
   trap cleanup EXIT INT TERM
   zfs set readonly=off "$USR_DATASET"; usr_was_writable=1
   # ... install operations ...
   zfs set readonly=on "$USR_DATASET"; usr_was_writable=0
   ```
5. **Unmerge before writing** -- `systemd-sysext unmerge` before modifying files under `/usr`, because the overlayfs mount can interfere with the ZFS readonly toggle
6. **Backup the original** before replacing any existing sysext
7. **Provide diagnostics on failure** -- if `systemd-sysext merge` fails, dump the host `os-release`, the sysext's `extension-release.*`, and `systemd-sysext status`

### NVIDIA-specific: toggle via middleware

When replacing TrueNAS's stock `nvidia.raw`, always toggle NVIDIA support through the middleware API:

```bash
# Before swapping
midclt call docker.update '{"nvidia": false}'

# ... swap the sysext ...

# After swapping
midclt call docker.update '{"nvidia": true}'
```

Skipping this can leave Docker in a bad state where it references a driver that's been unmerged.

### Interacting with the middleware (`midclt`)

`midclt call <method>` is how install and boot scripts talk to TrueNAS. Two TrueNAS-specific traps:

**TrueNAS does not ship `jq`; it does ship `python3`.** A script that pipes `midclt` output through `jq` will fail on a stock box. Parse output and build request payloads with python3 instead. Just as important, do not assemble JSON payloads by shell string interpolation (`"{\"uuid\":\"$x\"}"`) -- it breaks the moment a value contains a quote, brace, or backslash, and it is an injection vector if any value is user- or attacker-influenced. Pass the values to python3 as arguments and let `json.dumps` build the payload:

```bash
uuid="MIG-abc123"
payload="$(python3 -c 'import json,sys; print(json.dumps({"values":{"uuid":sys.argv[1]}}))' "$uuid")"
midclt call app.update "$app" "$payload"
```

**The middleware is not up yet at PREINIT time.** A PREINIT script runs before the middleware finishes starting, so early `midclt` calls fail with `Failed connection handshake`. Poll `midclt call system.ready` with a bounded timeout before any call that needs the middleware, and treat the timeout as non-fatal so a slow-starting middleware never blocks boot:

```bash
for _ in $(seq 1 5); do
    midclt call system.ready 2>/dev/null | grep -q true && break
    sleep 5
done
```

## Surviving reboots and TrueNAS updates

TrueNAS updates replace the rootfs, wiping everything in `/usr`, and recreate `/etc` (see [Search-path persistence](#search-path-persistence-reboots-vs-updates)). Any sysext or symlink placed there is gone. If your project doesn't handle persistence, it will silently break after every OS update.

### The PREINIT + data-pool pattern

Six of the seven org repos (all but nvidia-driver-support) use this:

1. **At install time**, store the sysext only on a ZFS data pool. Nothing is copied to the boot pool:
   ```
   /mnt/<pool>/.config/<your-project>/<name>.raw
   ```

2. **Register a PREINIT script** via TrueNAS middleware:
   ```bash
   midclt call initshutdownscript.create '{
     "type": "COMMAND",
     "command": "/mnt/<pool>/.config/<your-project>/preinit.sh",
     "when": "PREINIT",
     "enabled": true,
     "comment": "Load <your-project> sysext"
   }'
   ```

3. **The PREINIT script** runs on every boot (after ZFS pools mount, before apps start):
   - Symlinks `/run/extensions/<name>.raw` (or `/etc/extensions/<name>.raw`) directly to the data-pool path. A reboot clears `/run`, and an update or major upgrade recreates `/etc`, so the link must be rebuilt rather than trusted.
   - Runs `systemd-sysext refresh` + `ldconfig`
   - Loads kernel modules or starts the sysext's units

The PREINIT DB entry itself survives TrueNAS updates because it's stored in the middleware database, not on the filesystem.

Because `/usr/share/truenas/sysext-extensions/` is only a storage location and not a search path (see [Search-path persistence](#search-path-persistence-reboots-vs-updates)), the symlink can point straight at the data pool, and `systemd-sysext` loop-mounts the squashfs from there. This removes every write to the boot pool: no `zfs set readonly=off` on `/usr`, no copy into `/usr`, and no checksum-compare-and-restore step (there is only one copy, so nothing can drift across an update). The PREINIT shrinks to roughly one `ln -sf` plus a refresh.

### Replacing a stock sysext: the /usr swap

The data-pool pattern only works for additive sysexts. If your sysext **replaces** a stock one (same `extension-release` name, e.g. a full NVIDIA driver replacing TrueNAS's `nvidia.raw`), two sysexts cannot both publish that name, so the replacement has to take the stock file's place in `/usr`. nvidia-driver-support does this:

1. **At install time**, it saves the custom `nvidia.raw` to the data pool (`/mnt/<pool>/.config/nvidia-gpu/nvidia.raw`), toggles NVIDIA off through the middleware (see [NVIDIA-specific: toggle via middleware](#nvidia-specific-toggle-via-middleware)), unlocks `/usr`, and copies it over `/usr/share/truenas/sysext-extensions/nvidia.raw`.
2. **An update brings the stock file back**, because `/usr` is replaced.
3. **The PREINIT script** compares the SHA256 of the live `nvidia.raw` with the pool copy. If they differ, it unmerges, makes `/usr` writable, copies the pool copy back, restores readonly, relinks `/etc/extensions/nvidia.raw`, and merges.

Treat a failed hash as a mismatch and restore: two empty strings compare equal, so a bare equality check skips the restore exactly when something is already wrong. Use the trap from [Install script best practices](#install-script-best-practices) in the PREINIT too, so a signal mid-restore never leaves `/usr` writable.

### Why PREINIT and not POSTINIT

PREINIT runs after ZFS pools are mounted but before the middleware starts apps. POSTINIT runs after the middleware is up, by which time app containers may already be starting. For device drivers that apps depend on (Frigate needs Hailo/Coral, Plex needs NVIDIA), PREINIT is the only safe timing.

### Why not systemd WantedBy

Sysext-shipped systemd units with `[Install] WantedBy=multi-user.target` are silently skipped at boot on TrueNAS. No journal entries, no errors. The reliable pattern is the PREINIT approach described above, which does the work explicitly -- either `systemctl start <unit>` (as nvidia-mig-support does for its MIG setup service) or loading kernel modules directly with `insmod` (as hailo8-support and coral-pcie-support do).

For more on configuring PREINIT/POSTINIT scripts via the TrueNAS UI (rather than `midclt`), see the official [Init/Shutdown Scripts documentation](https://www.truenas.com/docs/scale/scaletutorials/systemsettings/advanced/manageinitshutdownscale/).

### Pool auto-detection

Install scripts should auto-detect the right ZFS data pool for persistent storage. A good detection order:

1. Explicit user flag (`--pool=NAME` or `--persist-path=PATH`)
2. Existing config directory (if upgrading an existing install)
3. Single data pool (if only one exists, use it)
4. Interactive prompt (if multiple pools exist)

Two constraints on wherever you land:

- **It must be a ZFS data pool under `/mnt`, never `/usr`.** `/usr` is wiped on every TrueNAS update -- that is the whole reason the pool copy exists -- so a copy placed there disappears exactly when it is needed. If you accept an arbitrary `--persist-path`, reject paths under `/usr` outright.
- **The install path must match where the PREINIT script looks at boot.** The boot script finds its `.raw` by scanning a fixed location (typically a `/mnt/*/.config/<your-project>/` glob). If you let the user point persistent storage somewhere that glob doesn't cover, the install succeeds but the boot-time step silently finds nothing, and the sysext vanishes on the next reboot or update. Constrain `--persist-path` to the shape the PREINIT script scans, rather than trusting any path.

## Version management

### Tracking upstream versions

A sysext project typically tracks two upstream sources: the TrueNAS version (which determines the kernel) and the driver version. Keeping these up to date manually is a common maintenance burden.

The recommended approach is an automated check on a schedule (e.g., daily cron via GitHub Actions) that:

1. Queries the upstream source for new versions
2. Gates on actual availability (e.g., wait for the TrueNAS ISO to be published, not just the tag)
3. Respects consumer constraints (e.g., don't bump a driver past the version pinned by the app that consumes it)
4. Updates a single source-of-truth file and triggers a build

### Single source of truth

Keep all tracked versions in one file (e.g., `.github/tracked-versions.json`) rather than scattered across multiple files (version, train, .gitmodules, workflow defaults). Multiple files that must be updated in lockstep inevitably drift.

## Release strategy

### Release tags

Put in the tag what decides whether a build can load, and end it with the workflow run number so every tag is unique and builds sort in order. The org repos use three shapes:

- `k<kernel>-<driver><version>-r<run>` (hailo8-support, coral-pcie-support, memryx-mx3-support), e.g. `k6.12.105-gasket1.0-18.4-r14`. A kernel module only loads on the exact kernel it was built for, so a build is kernel-exact and the kernel leads the tag. `get.sh` only considers builds for the running kernel (`uname -r`).
- `v<date>-r<run>` (cli-tools, prometheus-exporters), e.g. `v2026.12.13-r17`. These ship plain userspace binaries, so one release works on every TrueNAS version.
- `v<run>` (nvidia-driver-support, nvidia-mig-support). An nvidia-driver-support release is a snapshot of the install tooling and driver catalog, and the driver itself is built on the user's host. The MIG sysext is driver- and kernel-agnostic.

None of them puts a TrueNAS version in the tag. Which TrueNAS train a build is approved for is recorded at sign-off, not at build time (see [Human-gated promotion, per train](#human-gated-promotion-per-train)).

### Self-contained releases

Each release should carry everything needed for installation. An install script downloading a release should not need to also consult files on the `main` branch. Include:

- The sysext `.raw` image, unless its license bars redistribution (nvidia-driver-support ships none and builds `nvidia.raw` on the user's host)
- Checksum files (`.sha256`)
- The install script itself (as a release asset)
- Any metadata the install script needs, shipped as per-release assets rather than tracked in the source-of-truth versions file. For example, hailo8-support computes the firmware checksum at build time and uploads it as a `firmware.sha256` release asset, so the install script can verify firmware without consulting `main` or `tracked-versions.json`.

### Human-gated promotion, per train

A pass on one TrueNAS train (25.10; from 26 on the major version alone, so 27 for every 27.x release) says nothing about another: the kernel, base system and middleware APIs differ. So the org repos gate each build per train, and installs never follow GitHub's Latest:

1. Every build publishes a **pre-release** and opens a hardware-test issue (`preview-hardware-test` for a beta/RC train). hailo8-support, coral-pcie-support and memryx-mx3-support open one issue per build, for the train it was built for; the other four open one per supported train.
2. A tester runs the issue's procedure on real hardware and closes it as **completed**. Closing it as not planned changes nothing.
3. `promote.yml` runs on the close. It appends `<!-- verified-train: KEY -->` to the release notes and makes the pre-release a full release, in one update. Keep those together: a full release with no marker counts as approved for every train (that is how releases from before per-train sign-off stay installable), so even a moment between the two steps would expose the build to every train.
4. `get.sh` installs the newest release whose notes carry the box's train marker (and, in the three kernel-module repos, that was built for the running kernel). It never reads Latest. `promote.yml` moves Latest to the newest signed-off build on any train, but that is cosmetic.

[How releases work](how-releases-work.md) explains this flow for users.

## Ecosystem directory

Community projects building sysexts and drivers for TrueNAS SCALE (as of 2026-12-18):

### truenas-community-sysexts org

| Repo | Hardware | Description |
|------|----------|-------------|
| [cli-tools](https://github.com/truenas-community-sysexts/cli-tools) | None | Common command-line utilities missing from the stock image (btop, ncdu, yq, and more) |
| [coral-pcie-support](https://github.com/truenas-community-sysexts/coral-pcie-support) | Google Coral Edge TPU (PCIe/M.2) | gasket + apex kernel modules, built per TrueNAS kernel |
| [hailo8-support](https://github.com/truenas-community-sysexts/hailo8-support) | Hailo-8 AI accelerator | Kernel module, firmware and HailoRT userspace, built per TrueNAS kernel |
| [memryx-mx3-support](https://github.com/truenas-community-sysexts/memryx-mx3-support) | MemryX MX3 (M.2) | Kernel module, firmware and the mxa-manager daemon, built per TrueNAS kernel |
| [nvidia-driver-support](https://github.com/truenas-community-sysexts/nvidia-driver-support) | NVIDIA GPUs (Kepler and newer) | Replaces the stock `nvidia.raw` with a legacy, specific or custom driver built on the user's host |
| [nvidia-mig-support](https://github.com/truenas-community-sysexts/nvidia-mig-support) | NVIDIA MIG (RTX PRO 6000 Blackwell) | Lightweight MIG-only sysext that layers on whatever NVIDIA driver is installed |
| [prometheus-exporters](https://github.com/truenas-community-sysexts/prometheus-exporters) | None | Prometheus exporters (node, smartctl, nut, blackbox, snmp, ipmi) as systemd services |

### NVIDIA GPU driver sysexts

| Repo | Description |
|------|-------------|
| [zzzhouuu/truenas-nvidia-drivers](https://github.com/zzzhouuu/truenas-nvidia-drivers) | Legacy GPU driver build framework with pre-built artifacts. Covers GTX 700/900/10-series, Quadro M/P, Tesla M/P. |
| [biohazardious/truenas-nvidia-driver-updater](https://github.com/biohazardious/truenas-nvidia-driver-updater) | Docker-automated sysext builder for any NVIDIA driver version. Uses the filesystem-diff assembly approach. |
| [binary-person/truenas-nvidia-raw-builder](https://github.com/binary-person/truenas-nvidia-raw-builder) | Interactive install script with pre-built releases covering multiple TrueNAS and NVIDIA version combinations. |
| [oxc/truenas-nvidia-legacy](https://github.com/oxc/truenas-nvidia-legacy) | Clean Dockerfile-based legacy driver builder with thorough depmod handling. |
| [Renari/truenas-legacy-nvidia-driver](https://github.com/Renari/truenas-legacy-nvidia-driver) | Minimal wrapper around truenas/scale-build for producing legacy nvidia.raw via CI. |

### Other driver projects

| Repo | Hardware | Description |
|------|----------|-------------|
| [cbetti/truenas-coral-pcie-driver-helper](https://github.com/cbetti/truenas-coral-pcie-driver-helper) | Google Coral Edge TPU (PCIe/M.2) | DKMS-based driver build scripts (not sysext). Excellent documentation of TrueNAS-specific DKMS quirks. |

## Further reading

- [TrueNAS Developer Mode (Unsupported)](https://www.truenas.com/docs/scale/scaletutorials/systemsettings/advanced/developermode/) -- official docs on `systemd-sysext unmerge` and enabling dev tools
- [Managing Init/Shutdown Scripts](https://www.truenas.com/docs/scale/scaletutorials/systemsettings/advanced/manageinitshutdownscale/) -- official docs on PREINIT/POSTINIT via the UI
- [HomeLabProject: TrueNAS Build Nvidia vGPU Driver extensions (systemd-sysext)](https://www.homelabproject.cc/posts/truenas/truenas-build-nvidia-vgpu-driver-extensions-systemd-sysext/) -- detailed walkthrough of building sysexts via `scale-build`
- [CodeZ.one: Adding your driver to TrueNAS](https://www.codez.one/adding-your-driver-to-truenas/) -- walkthrough of the sysext directory structure and extension-release file
- [NVIDIA Kernel Module Change in TrueNAS 25.10](https://forums.truenas.com/t/nvidia-kernel-module-change-in-truenas-25-10-what-this-means-for-you/51070) -- TrueNAS forum thread where much of the community sysext work was discussed
- [systemd-sysext man page](https://www.freedesktop.org/software/systemd/man/latest/systemd-sysext.html) -- upstream documentation for the `systemd-sysext` mechanism
- [truenas/scale-build](https://github.com/truenas/scale-build) -- the official TrueNAS SCALE build system, including the `NvidiaExtension` class that produces the stock `nvidia.raw`

## Contributing

This guide is a living document. If you've discovered a TrueNAS sysext pattern that should be documented here, or if something in this guide is wrong or outdated, please [open an issue](https://github.com/truenas-community-sysexts/.github/issues).
