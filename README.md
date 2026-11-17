# apt-up

A comprehensive update script for Debian-based systems, designed to streamline system maintenance.
It can be run as an interactive one-shot, or unattended from cron with a config file, hooks, and logging.
**apt-up** handles kernel firmware updates, system package upgrades, Flatpak updates and cleanup, old kernel & header cleanup, and cache management.
Built with flexibility and extensibility in mind, it supports colored output, interactive and non-interactive modes, custom pre/post/failure hooks, a full dry-run mode, and detailed logging.

## Features
- **Firmware Updates:** Pulls the latest linux-firmware via Git (default: git.kernel.org; GitLab upstream available in config for bleeding-edge hardware support) and installs it into `/lib/firmware/updates`, which the kernel and initramfs tools search first. Distro firmware packages can't overwrite it, and apt-up never touches the files your packages own. By default firmware updates are paired with kernel installs, so both reboot-requiring changes land together.

- **System Updates:** Runs `aptitude full-upgrade` for packages.

- **Distribution Upgrades:** Optional major version upgrade using `apt full-upgrade` (per the Debian upgrade guide).

- **Dry-Run Mode:** Preview all changes without modifying the system.

- **Flatpak Support:** Updates Flatpak apps if installed, then removes runtimes no app uses anymore. It's careful about per-user installs, whose runtime use Flatpak can't see from root.

- **Kernel Cleanup:** Removes outdated kernels and their headers, always keeping the running kernel plus a fallback.

- **Cache Cleaning:** Clears the apt package cache.

- **Extensible via Hooks:** Pre, post, and failure hooks in `/etc/apt-up.d` for customization.

- **Unattended-Friendly:** No prompts, keeps your config files on package conflicts, plain output when not on a terminal, and a run lock so overlapping runs can't collide.

- **Resource Control:** Adjustable nice and ionice for non-interactive runs.

- **Logging:** Optional logs to `/var/log/apt-up.log`.

## Requirements
- `Debian`-based system (e.g. Debian, Mint, Ubuntu, etc.)

- `Bash` (launching it with `sh` re-runs it under bash automatically).

- `aptitude` (required, auto-installs if missing).

- `Root` privileges (sudo or direct root), including for `--dry-run`.

- **Optional:**

  - `flatpak`

  - `git` (for firmware updates; installed on first use when firmware updates are enabled).

  - `initramfs-tools` or `dracut` (to rebuild initramfs images after firmware updates).

  - `ionice` (for lower I/O priority in non-interactive mode).

## Installation
Download:
```bash
wget https://raw.githubusercontent.com/cwadge/apt-up/main/apt-up -O apt-up
```
Or clone the repo:
```bash
git clone https://github.com/cwadge/apt-up.git
cd apt-up
```

Make executable:
```bash
chmod +x apt-up
```

(Optional but recommended) Install System-Wide:
```bash
sudo mv apt-up /usr/local/sbin/apt-up
```

Or download + install all at once:
```bash
sudo wget https://raw.githubusercontent.com/cwadge/apt-up/main/apt-up -O /usr/local/sbin/apt-up && sudo chmod 755 /usr/local/sbin/apt-up
```

Then create the config file and hook directories:
```bash
sudo apt-up --install
```

## Usage
Run interactively:
```bash
sudo apt-up
```
Run non-interactively:
```bash
sudo apt-up --no-interactive
```
### Options
```
--no-interactive     Run without user interaction
--no-firmware        Skip firmware updates
--no-update-system   Skip system package updates
--no-dist-upgrade    Skip distribution upgrade
--no-flatpak         Skip Flatpak updates (and Flatpak cleanup)
--no-flatpak-cleanup Skip removing unused Flatpak runtimes
--no-kernel-cleanup  Skip removal of old kernels
--no-cache-clean     Skip cleaning package caches
--no-hooks           Skip running hook scripts
--interactive        Run the script in interactive mode
--update-firmware    Always update system firmware
--firmware-on-kernel Update firmware when a kernel was installed since the
                     last firmware sync (default)
--update-system      Update system packages
--dist-upgrade       Perform distribution upgrade (uses apt instead of aptitude)
--update-flatpak     Perform Flatpak updates
--flatpak-cleanup    Remove unused Flatpak runtimes after updating
--kernel-cleanup     Remove old kernels and headers
--cache-clean        Clean the apt package cache
--run-hooks          Run scripts in hook directories
--dry-run            Show what would be done without making changes
--dry-run-hooks      Run hook scripts in dry-run mode (default; IS_DRY_RUN=true is exported)
--no-dry-run-hooks   List hooks in dry-run mode but do not execute them
--help               Display this help message

Maintenance actions (run instead of an update):
--install            Create the config file, hook directories and sample hook
                     where missing. Never overwrites anything that exists.
--reset-config       Restore /etc/apt-up.conf to defaults. The current file is
                     backed up alongside it first; hooks are not touched.
--purge-firmware     Remove the git firmware tree from /lib/firmware/updates and
                     fall back to distro-packaged firmware.
```
Command-line options override the config file.

### Configuration

Edit `/etc/apt-up.conf` (created by `sudo apt-up --install`). Every setting is documented inline. To start over, `sudo apt-up --reset-config` restores the defaults and saves your current file as `/etc/apt-up.conf.bak.<timestamp>`.

Most toggles are simple booleans. `ENABLE_FIRMWARE_UPDATE` takes three values:

| Value    | Behavior |
| -------- | -------- |
| `kernel` | Update firmware when a kernel has been installed since the last firmware sync (default) |
| `true`   | Always update firmware |
| `false`  | Never update firmware |

The `kernel` default exists because a kernel install sets a new boot target and
rebuilds the initramfs anyway. Refreshing firmware alongside it means the new
kernel boots with current firmware, and both reboot-requiring changes land
together instead of on separate days. Detection compares installed
`linux-image-*` package names *and* versions against the last firmware sync, so
ABI-stable point releases that upgrade in place still count, as do kernels
installed outside apt-up (e.g. by unattended-upgrades or a manual `apt install`).

### Unattended Runs (cron)

With `--no-interactive` (or `INTERACTIVE=false` in the config), apt-up:

- answers package manager prompts automatically, and keeps your existing config files when a package ships a new version of one (`--force-confdef --force-confold`);
- lists unused Flatpak runtimes instead of removing them if any user has per-user Flatpak apps (see [Flatpak Cleanup](#flatpak-cleanup));
- runs at reduced CPU and I/O priority (`NICE_LEVEL`, `IONICE_CLASS`, `IONICE_LEVEL`);
- prints plain text without color codes when output isn't a terminal, so cron mail and logs stay readable;
- refuses to start if another apt-up run is already in progress.

Example `/etc/cron.d/apt-up`, running nightly at 4:30:
```
30 4 * * * root /usr/local/sbin/apt-up --no-interactive
```
Set `ENABLE_LOGGING=true` in the config to also keep a log at `/var/log/apt-up.log`. Failure hooks (see [Hooks](#hooks)) are a good place to send yourself a notification when an unattended run fails.

## Flatpak Cleanup

After updating Flatpaks, apt-up removes runtimes and extensions in the system installation that no installed app uses anymore (`flatpak uninstall --unused --system`). Old runtime branches pile up as apps move to newer ones, and they're often hundreds of MB each.

There's one catch: apps installed per-user (`flatpak install --user`) can use runtimes from the system installation, and Flatpak only checks the current user's apps when deciding what's unused. apt-up runs as root, so it can't see what your per-user apps need. So when any user on the machine has per-user Flatpak apps:

- interactive runs list the unused runtimes and ask before removing them (default: no);
- unattended runs list them and leave them in place, with the command to remove them yourself once you've checked.

Set `FLATPAK_CLEANUP_WITH_USER_APPS=true` to remove them anyway, or `ENABLE_FLATPAK_CLEANUP=false` (or `--no-flatpak-cleanup`) to turn the cleanup off. Per-user installations themselves are never touched, and app data in `~/.var/app` is never deleted. On the common setup, where Flatpaks are installed system-wide, the cleanup just runs.

## Firmware

apt-up keeps a shallow clone of linux-firmware in `/var/cache/linux-firmware` and installs it into `/lib/firmware/updates`. The kernel, initramfs-tools, and dracut all search that directory before `/lib/firmware`, so the newer upstream files take priority while your distro's firmware packages stay exactly as packaged. Any firmware upstream doesn't carry still loads from the distro copies.

Each update is built in a staging directory and swapped into place in one step, then the initramfs images for all kernels are regenerated. If anything fails along the way, the previously installed firmware stays active and the next run tries again.

To check what's installed:
```bash
# Installed firmware commit vs. the current upstream commit
cat /var/lib/apt-up/firmware.installed
git ls-remote https://git.kernel.org/pub/scm/linux/kernel/git/firmware/linux-firmware.git refs/heads/main

# Confirm the initramfs carries the updated files (e.g. for amdgpu)
lsinitramfs /boot/initrd.img-$(uname -r) | grep firmware/updates/amdgpu
```

To go back to distro firmware only, set `ENABLE_FIRMWARE_UPDATE=false` and run:
```bash
sudo apt-up --purge-firmware
```
While firmware updates are disabled, apt-up warns on each run if a previously installed tree is still overriding your distro firmware.

**Note:** apt-up replaces `/lib/firmware/updates` as a whole on every sync, so don't keep your own firmware overrides there.

## Kernel Cleanup

apt-up keeps:
- the running kernel, and
- the newest installed kernel, or, if you're already running the newest, the one before it.

Every other versioned kernel image is purged along with its headers, including the shared header packages (`linux-headers-<version>-common` on Debian, `linux-headers-<version>` on Ubuntu/Mint). Debian `-unsigned` images are matched to their real kernel version, `-dbg` packages are left alone, and meta-packages such as `linux-image-amd64` are never touched. If you run a self-built kernel that isn't packaged, the two newest packaged kernels are kept as fallbacks.

## Dry-Run Mode

Preview all changes before committing to them with `--dry-run`. This mode shows what would happen without modifying your system.

**Important:** Dry-run mode **does** download package lists (via `apt update` / `aptitude update`) to show accurate information about available updates. This is necessary to provide meaningful previews. However, no packages are installed, removed, or upgraded, and nothing else on the system is changed.

### What Gets Checked

- **System Updates:** Downloads package lists, then shows what would be upgraded (using `aptitude -s`)
- **Flatpak Updates:** Shows available Flatpak updates (using `flatpak remote-ls --updates`)
- **Flatpak Cleanup:** Lists unused runtimes that would be removed, and whether an unattended run would leave them in place
- **Firmware:** Compares the installed firmware against the upstream repository without downloading it (in the default `kernel` mode, when a kernel is pending or was installed since the last sync)
- **Kernel Cleanup:** Lists old kernels and headers that would be removed with size estimates
- **Cache Cleaning:** Shows the current cache size that would be freed
- **Distribution Upgrades:** Downloads package lists, then simulates the upgrade process (using `apt -s`)

### Usage

Basic dry-run:
```bash
sudo apt-up --dry-run
```

Dry-run for specific operations:
```bash
# Preview distribution upgrade
sudo apt-up --dry-run --dist-upgrade

# Check kernel cleanup only
sudo apt-up --dry-run --no-update-system --no-firmware --no-flatpak --no-cache-clean
```

### Hook Scripts

By default, hook scripts **are executed** during dry-run mode. Before any hooks run, apt-up exports `IS_DRY_RUN=true` into the environment so that hook scripts can detect dry-run mode and skip their own side effects:

```bash
#!/bin/bash
# Example hook with IS_DRY_RUN awareness

if [ "${IS_DRY_RUN:-false}" = "true" ]; then
    echo "[DRY-RUN] Would perform custom action"
    exit 0
fi

# Normal execution
echo "Performing custom action..."
```

If a hook runs during dry-run but contains no reference to `IS_DRY_RUN`, apt-up prints a warning to flag that it may not be dry-run-aware:

```
[WARNING] Hook '50-legacy-hook' does not check IS_DRY_RUN and may make unintended changes
```

To skip hook execution entirely during dry-run (listing hooks instead), use `--no-dry-run-hooks` on the command line or set `DRY_RUN_HOOKS=false` in `/etc/apt-up.conf`:

```bash
# Skip hook execution during --dry-run; only list what would run
sudo apt-up --dry-run --no-dry-run-hooks
```

```
[INFO] Running pre hooks
[DRY-RUN] Would run hook: 00-example
[DRY-RUN] Would run hook: 50-ge-proton
```

### Example Output

```
$ sudo apt-up --dry-run
[INFO] Loading configuration from /etc/apt-up.conf
╔════════════════════════════════════════════════════════════════╗
║                 Exporting global variables...                  ║
╚════════════════════════════════════════════════════════════════╝
[INFO] Exporting: IS_DRY_RUN=true (for hook scripts)

╔════════════════════════════════════════════════════════════════╗
║             DRY-RUN MODE: no changes will be made              ║
╚════════════════════════════════════════════════════════════════╝

╔════════════════════════════════════════════════════════════════╗
║                 Running pre-update scripts...                  ║
╚════════════════════════════════════════════════════════════════╝
[INFO] Running pre hooks
[INFO] Running hook: 00-example
[DRY-RUN] 00-example: would perform pre-update actions
╔════════════════════════════════════════════════════════════════╗
║                  Simulating system update...                   ║
╚════════════════════════════════════════════════════════════════╝
[DRY-RUN] Downloading latest package lists...
...
╔════════════════════════════════════════════════════════════════╗
║                  Showing available updates...                  ║
╚════════════════════════════════════════════════════════════════╝
[DRY-RUN] Packages that would be upgraded/installed:
The following NEW packages will be installed:
  linux-headers-6.12.57+deb13-amd64 linux-headers-6.12.57+deb13-common
  linux-image-6.12.57+deb13-amd64
The following packages will be upgraded:
  firefox-esr linux-headers-amd64 linux-image-amd64
3 packages upgraded, 3 newly installed, 0 to remove and 0 not upgraded.
[DRY-RUN] Summary: 3 to upgrade, 3 to install, 0 to remove
╔════════════════════════════════════════════════════════════════╗
║                  Checking flatpak updates...                   ║
╚════════════════════════════════════════════════════════════════╝
[DRY-RUN] Checking for available Flatpak updates...
[DRY-RUN] No Flatpak updates available
╔════════════════════════════════════════════════════════════════╗
║              Checking unused Flatpak runtimes...               ║
╚════════════════════════════════════════════════════════════════╝
[DRY-RUN] Unused Flatpak runtimes and extensions in the system installation:
[DRY-RUN]   - org.freedesktop.Platform 23.08
[DRY-RUN]   - org.freedesktop.Platform.GL.default 23.08
[DRY-RUN] Would remove them with: flatpak uninstall --unused --system
╔════════════════════════════════════════════════════════════════╗
║                   Checking apt cache size...                   ║
╚════════════════════════════════════════════════════════════════╝
[DRY-RUN] Would clean apt cache (~1.3G)
╔════════════════════════════════════════════════════════════════╗
║                    Checking old kernels...                     ║
╚════════════════════════════════════════════════════════════════╝
[DRY-RUN] Current running kernel: 6.12.48+deb13-amd64
[DRY-RUN] Latest installed kernel: 6.12.48+deb13-amd64
[DRY-RUN] Keeping: 6.12.48+deb13-amd64 6.12.43+deb13-amd64
[DRY-RUN] Would remove these packages:
[DRY-RUN]   - linux-headers-6.12.38+deb13-amd64
[DRY-RUN]   - linux-headers-6.12.38+deb13-common
[DRY-RUN]   - linux-image-6.12.38+deb13-amd64
[DRY-RUN] Would free approximately: 412.6 MB
╔════════════════════════════════════════════════════════════════╗
║                  Checking firmware status...                   ║
╚════════════════════════════════════════════════════════════════╝
[INFO] Kernel update pending, firmware update would be paired with it.
[DRY-RUN] New firmware available:
[DRY-RUN]   Installed: 2208e9f1c3a4
[DRY-RUN]   Remote:    38de2359e280
[DRY-RUN] Would install it into /lib/firmware/updates and update initramfs for all kernels
╔════════════════════════════════════════════════════════════════╗
║                      Dry-run complete...                       ║
╚════════════════════════════════════════════════════════════════╝
[DRY-RUN] Would sync buffers to disk
╔════════════════════════════════════════════════════════════════╗
║                 Running post-update scripts...                 ║
╚════════════════════════════════════════════════════════════════╝
[INFO] Running post hooks
[INFO] Running hook: 50-ge-proton
[DRY-RUN] Would update GE-Proton: GE-Proton10-29 → GE-Proton10-30
╔════════════════════════════════════════════════════════════════╗
║                           Finished.                            ║
╚════════════════════════════════════════════════════════════════╝
```

## Distribution Upgrades

**apt-up** can perform major distribution version upgrades using the `--dist-upgrade` option. This feature uses `apt full-upgrade` instead of `aptitude full-upgrade`, per the Debian upgrade guide.

### Important Notes

- Distribution upgrades are **disabled by default** for safety
- This feature works with any Debian-based distribution (Debian, Ubuntu, Mint, etc.)
- **Always point your apt sources at the new release before running.** apt-up warns if they still reference the release that's currently installed.
- The upgrade process can take considerable time and may require manual intervention

### Preparation Steps

Before performing a distribution upgrade:

1. **Backup your system and important data**
2. **Update your apt sources** to the new release codename (e.g., trixie → forky, jammy → noble). Depending on your system they live in `/etc/apt/sources.list.d/*.sources` (deb822 format, `Suites:` lines) and/or `/etc/apt/sources.list`:
   ```bash
   sudo nano /etc/apt/sources.list.d/debian.sources
   ```
3. **Review the release notes for your distribution**
4. **Ensure adequate disk space** (check with `df -h`)
5. **Consider running from a terminal multiplexer** (tmux or screen) for stability

### Usage

Interactive mode (recommended):
```bash
sudo apt-up --dist-upgrade
```

Non-interactive mode (for automation; existing config files are kept on conflicts):
```bash
sudo apt-up --dist-upgrade --no-interactive
```

Enable in config file:
```bash
# In /etc/apt-up.conf, uncomment:
ENABLE_DIST_UPGRADE=true
```

### What It Does

The distribution upgrade process:
1. Checks your apt sources (`sources.list` and `sources.list.d/`, both formats)
2. Provides warnings and pre-upgrade checklist
3. Updates package lists from new repositories
4. Performs minimal upgrade (`apt upgrade`)
5. Performs full upgrade (`apt full-upgrade`)
6. Provides post-upgrade recommendations

### Post-Upgrade

After a successful upgrade:
- Reboot the system when convenient
- Review system logs for errors
- Remove obsolete packages: `sudo apt autoremove`
- Verify critical services are running

## Example Run
Here's what it looks like in action: a new kernel arrives, the old one is cleaned up, firmware is refreshed to go with it, then a custom hook script runs:
```
[INFO] Loading configuration from /etc/apt-up.conf
╔════════════════════════════════════════════════════════════════╗
║                 Exporting global variables...                  ║
╚════════════════════════════════════════════════════════════════╝
[INFO] Exporting: IGNORE_CC_MISMATCH=1
[INFO] Exporting: GE_PROTON_TARGET=/home/gamer_account/.steam/steam/compatibilitytools.d
╔════════════════════════════════════════════════════════════════╗
║                 Running pre-update scripts...                  ║
╚════════════════════════════════════════════════════════════════╝
[INFO] Running pre hooks
╔════════════════════════════════════════════════════════════════╗
║                 Checking for updated files...                  ║
╚════════════════════════════════════════════════════════════════╝
Hit http://deb.xanmod.org releases InRelease
Hit https://security.debian.org/debian-security trixie-security InRelease
Hit https://deb.debian.org/debian trixie InRelease
Hit https://deb.debian.org/debian trixie-updates InRelease
Hit https://repo.steampowered.com/steam stable InRelease

╔════════════════════════════════════════════════════════════════╗
║                 Updating files if necessary...                 ║
╚════════════════════════════════════════════════════════════════╝
The following NEW packages will be installed:
  linux-headers-6.17.8-x64v3-xanmod1 linux-image-6.17.8-x64v3-xanmod1
The following packages will be upgraded:
  linux-xanmod-x64v3
1 packages upgraded, 2 newly installed, 0 to remove and 0 not upgraded.
...
╔════════════════════════════════════════════════════════════════╗
║                  Updating flatpak packages...                  ║
╚════════════════════════════════════════════════════════════════╝
Looking for updates…

Nothing to do.
╔════════════════════════════════════════════════════════════════╗
║              Removing unused Flatpak runtimes...               ║
╚════════════════════════════════════════════════════════════════╝
[INFO] No unused Flatpak runtimes.
╔════════════════════════════════════════════════════════════════╗
║                 Cleaning out the apt cache...                  ║
╚════════════════════════════════════════════════════════════════╝
[INFO] Finished cleaning cache.
╔════════════════════════════════════════════════════════════════╗
║                 Purge old kernels & headers...                 ║
╚════════════════════════════════════════════════════════════════╝
[INFO] Current running kernel: 6.17.7-x64v3-xanmod1
[INFO] Latest installed kernel: 6.17.8-x64v3-xanmod1
[INFO] Keeping: 6.17.7-x64v3-xanmod1 6.17.8-x64v3-xanmod1
[INFO] Found old kernels and headers to remove:
[INFO]   - linux-headers-6.17.6-x64v3-xanmod1
[INFO]   - linux-image-6.17.6-x64v3-xanmod1
[INFO] Removing old kernel packages...
...
╔════════════════════════════════════════════════════════════════╗
║                  Updating kernel firmware...                   ║
╚════════════════════════════════════════════════════════════════╝
[INFO] Kernel installed since the last firmware sync, pairing a firmware update with it.
[INFO]   linux-image-6.17.8-x64v3-xanmod1 6.17.8-x64v3-xanmod1-0
[INFO] Checking for firmware updates...
From https://git.kernel.org/pub/scm/linux/kernel/git/firmware/linux-firmware.git
 * branch            main       -> FETCH_HEAD
[INFO] Installing firmware 38de2359e280 into a staging directory...
[INFO] Updating initramfs...
update-initramfs: Generating /boot/initrd.img-6.17.8-x64v3-xanmod1
update-initramfs: Generating /boot/initrd.img-6.17.7-x64v3-xanmod1
[INFO] Firmware 38de2359e280 is now active in /lib/firmware/updates.
╔════════════════════════════════════════════════════════════════╗
║                 Syncing buffers out to disk...                 ║
╚════════════════════════════════════════════════════════════════╝
[INFO] Disk sync completed successfully.
╔════════════════════════════════════════════════════════════════╗
║                 Running post-update scripts...                 ║
╚════════════════════════════════════════════════════════════════╝
[INFO] Running post hooks
[INFO] Running hook: 50-ge-proton
Checking for GE-Proton updates...
Using overridden Steam directory: /home/gamer_account/.steam/steam/compatibilitytools.d
Latest version: GE-Proton10-30
GE-Proton10-30 already installed at /home/gamer_account/.steam/steam/compatibilitytools.d/GE-Proton10-30
No installation needed.
Cleaning up old GE-Proton versions...
No old versions to clean up.
Done!
╔════════════════════════════════════════════════════════════════╗
║                           Finished.                            ║
╚════════════════════════════════════════════════════════════════╝
```
(Normally output is color-coded, if the terminal supports it.)

## Hooks
If you want to extend apt-up's functionality, you can add custom scripts to:
- `/etc/apt-up.d/pre.d/` (before updates).

- `/etc/apt-up.d/post.d/` (after updates).

- `/etc/apt-up.d/fail.d/` (when a run aborts with a fatal error).

Run `sudo apt-up --install` to create these directories (with a sample hook in `pre.d`).

How hooks are run:
- Every executable file directly inside each directory runs, in lexical order. Prefix names with `NN-` to control the sequence (e.g. `10-snapshot`, `50-ge-proton`).
- Hooks named `NN-critical-*` (e.g. `00-critical-check`) abort the whole run if they exit non-zero; the failure hooks then run. Other hooks that fail produce a warning and the run continues.
- Hooks run with stdin redirected from `/dev/null`, so they must not wait for input.
- Anything in `EXPORT_VARS` (see `/etc/apt-up.conf`) is exported to hooks, along with `IS_DRY_RUN=true` during dry runs.

Hooks run in dry-run mode by default with `IS_DRY_RUN=true` exported — implement it in your hook to skip side effects gracefully. See [Dry-Run Mode > Hook Scripts](#hook-scripts) for full details.

## Files

| Path | Purpose |
| ---- | ------- |
| `/etc/apt-up.conf` | Configuration |
| `/etc/apt-up.d/{pre,post,fail}.d/` | Hook scripts |
| `/var/cache/linux-firmware/` | Shallow linux-firmware git clone |
| `/lib/firmware/updates/` | Installed upstream firmware (managed by apt-up) |
| `/var/lib/apt-up/` | State: installed firmware commit, kernels at last firmware sync |
| `/var/log/apt-up.log` | Log file (when `ENABLE_LOGGING=true`) |
| `/run/apt-up.lock` | Run lock |

## License

GNU General Public License v2.0 or later ([LICENSE](https://www.gnu.org/licenses/old-licenses/gpl-2.0.en.html)) - contributions must remain open-source.

## Contributing

You know the drill: fork, open an issue or submit a pull request. 

---

_A tool for maintaining Debian-based systems by Chris Wadge_
