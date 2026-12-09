# apt-up

A comprehensive update script for Debian-based systems, designed to streamline system maintenance.
It can be run as an interactive one-shot, or unattended from cron with a config file, hooks, and logging.
**apt-up** handles kernel firmware updates, system package upgrades, Flatpak updates and cleanup, old kernel & header cleanup, and cache management.
Built with flexibility and extensibility in mind, it supports colored output, interactive and non-interactive modes, custom pre/post/failure hooks, a full dry-run mode, and detailed logging.

## Features
- **Firmware Updates:** Pulls the latest linux-firmware via Git (default: git.kernel.org; GitLab upstream available in config for bleeding-edge hardware support) and installs it into `/lib/firmware/updates`, which the kernel and initramfs tools search first. Distro firmware packages can't overwrite it, and apt-up never touches the files your packages own. By default firmware updates are paired with kernel installs, so both reboot-requiring changes land together.

- **System Updates:** Runs `aptitude full-upgrade` for packages.

- **Release Upgrades:** `--dist-upgrade` checks the machine first (target release and upgrade path, disk space, packages the upgrade can't move, held packages, stray third-party sources, SSH without tmux), then upgrades the way the Debian release notes describe, on Debian, Devuan, Ubuntu and Linux Mint. Interactive only, and resumable if interrupted. Normal runs never cross into a new release, even when a `stable` alias moves.

- **Dry-Run Mode:** Preview all changes without modifying the system.

- **Flatpak Support:** Updates Flatpak apps if installed, then removes runtimes no app uses anymore. It's careful about per-user installs, whose runtime use Flatpak can't see from root. Optionally, it also clears app data left behind by uninstalled apps.

- **Kernel Cleanup:** Removes outdated kernels and their headers, always keeping the running kernel plus a fallback.

- **Cache Cleaning:** Clears the apt package cache.

- **Extensible via Hooks:** Pre, post, and failure hooks in `/etc/apt-up.d` for customization.

- **Unattended-Friendly:** No prompts, keeps your config files on package conflicts, plain output when not on a terminal, and a run lock so overlapping runs can't collide.

- **Resource Control:** Adjustable nice and ionice for non-interactive runs.

- **Logging:** Optional logs to `/var/log/apt-up.log`.

## Requirements
- `Debian`-based system (e.g. Debian, Devuan, Ubuntu, Mint, etc.)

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
--no-flatpak         Skip Flatpak updates (and Flatpak cleanup)
--no-flatpak-cleanup Skip removing unused Flatpak runtimes
--no-flatpak-data-cleanup
                     Skip removing app data left by uninstalled Flatpak apps
--no-kernel-cleanup  Skip removal of old kernels
--no-cache-clean     Skip cleaning package caches
--no-hooks           Skip running hook scripts
--interactive        Run the script in interactive mode
--update-firmware    Always update system firmware
--firmware-on-kernel Update firmware when a kernel was installed since the
                     last firmware sync (default)
--update-system      Update system packages
--dist-upgrade       Upgrade to a new release after checking the system first.
                     Interactive only; point your apt sources at the new
                     release before running it.
--update-flatpak     Perform Flatpak updates
--flatpak-cleanup    Remove unused Flatpak runtimes after updating
--flatpak-data-cleanup
                     Remove app data (~/.var/app) left by uninstalled Flatpak
                     apps; asks first, and only lists in unattended runs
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
                     archived under /var/backups/apt-up first; hooks are not touched.
--purge-firmware     Remove the git firmware tree from /lib/firmware/updates and
                     fall back to distro-packaged firmware.
```
Command-line options override the config file.

### Configuration

Edit `/etc/apt-up.conf` (created by `sudo apt-up --install`). Every setting is documented inline. To start over, `sudo apt-up --reset-config` restores the defaults and archives your current file as `/var/backups/apt-up/etc/apt-up.conf.<timestamp>`.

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
- never upgrades to a new release: if apt suddenly targets one (edited sources, or a `stable` alias moving on release day), the run stops with an error instead;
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

### Leftover app data (optional)

Uninstalling a Flatpak app normally leaves its data behind in `~/.var/app/<app-id>`: settings, saves, caches, and for something like Steam, whole game libraries. With `ENABLE_FLATPAK_DATA_CLEANUP=true` (or `--flatpak-data-cleanup`), apt-up finds that data for every user, meaning directories whose app is neither installed system-wide nor in that user's own installation, and lists it with sizes:

```
[INFO] App data left by uninstalled Flatpak apps:
[INFO]   gen             2.1G  com.example.OldGame
[INFO]   chris            48M  org.example.Editor
[INFO]   Total: 2.2G
[INFO] Each app's config/ is archived under /var/backups/apt-up first; data/ and cache/ are deleted.
==> Remove it? [y/N]
```

It's off by default because it deletes user data, game saves included:

- Interactive runs ask first (default no). Unattended runs only list.
- Before deleting, each app's `config/` is archived as `/var/backups/apt-up/home/<user>/.var/app/<app-id>/config.<timestamp>.tar.gz`. `data/` and `cache/` are deleted outright, since that's where the space goes.
- `FLATPAK_DATA_KEEP` lists app IDs whose data should always be kept, e.g. apps you intend to reinstall.
- Everything that touches a user's files (measuring, archiving, deleting) runs as that user, and symlinked `~/.var` directories are skipped. A user can't trick root into reading or deleting anything they couldn't themselves.
- If the list of installed apps can't be read, nothing is touched.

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

### Leftovers from the old layout

Older versions of apt-up copied the whole linux-firmware checkout straight into `/lib/firmware`, docs and sources included. Moving to `/lib/firmware/updates` removed the copies the new tree overrides, but not the rest: the checkout's own files, and firmware upstream has since dropped. Some of those stale plain files would outrank packaged firmware of the same name, since distros now ship it `.zst`-compressed and the kernel tries plain names first.

apt-up recognizes these by the checkout's `copy-firmware.sh` sitting in `/lib/firmware`, which no package installs there. It moves out the files that provably came from linux-firmware (listed by the git checkout or by the `WHENCE` file the old copy left behind) and that no package owns. They go to `/var/backups/apt-up/firmware-legacy-<timestamp>/` rather than being deleted. Anything else unowned in `/lib/firmware`, such as firmware you installed by hand, is left alone and counted. This happens once, after a normal firmware sync or on `--purge-firmware`, and `--dry-run` previews it.

## Kernel Cleanup

apt-up keeps:
- the running kernel, and
- the newest installed kernel, or, if you're already running the newest, the one before it.

Every other versioned kernel image is purged along with its headers, including the shared header packages (`linux-headers-<version>-common` on Debian, `linux-headers-<version>` on Ubuntu/Mint). Debian `-unsigned` images are matched to their real kernel version, `-dbg` packages are left alone, and meta-packages such as `linux-image-amd64` are never touched. If you run a self-built kernel that isn't packaged, the two newest packaged kernels are kept as fallbacks.

Any config files the purged packages own are archived under `/var/backups/apt-up` first.

## Dry-Run Mode

Preview all changes before committing to them with `--dry-run`. This mode shows what would happen without modifying your system.

**Important:** Dry-run mode **does** download package lists (via `aptitude update`, or `apt-get update` for release upgrades) to show accurate information about available updates. This is necessary to provide meaningful previews. However, no packages are installed, removed, or upgraded, and nothing else on the system is changed.

### What Gets Checked

- **System Updates:** Downloads package lists, then shows what would be upgraded (using `aptitude -s`)
- **Flatpak Updates:** Shows available Flatpak updates (using `flatpak remote-ls --updates`)
- **Flatpak Cleanup:** Lists unused runtimes that would be removed, and whether an unattended run would leave them in place
- **Firmware:** Compares the installed firmware against the upstream repository without downloading it (in the default `kernel` mode, when a kernel is pending or was installed since the last sync)
- **Kernel Cleanup:** Lists old kernels and headers that would be removed with size estimates
- **Cache Cleaning:** Shows the current cache size that would be freed
- **Release Upgrades:** Downloads package lists, runs the same pre-upgrade checks as a real run, then simulates the upgrade (using `apt-get -s`) and lists what it would remove

### Usage

Basic dry-run:
```bash
sudo apt-up --dry-run
```

Dry-run for specific operations:
```bash
# Preview a release upgrade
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

## Release Upgrades

`--dist-upgrade` moves the system to a new release, for example Debian trixie → forky. Point your apt sources at the new release first, then run:

```bash
sudo apt-up --dist-upgrade
```

It runs interactively only. A release upgrade can stop to ask about config files, services and removals, so `--dist-upgrade` refuses to run with `--no-interactive` (a `--dry-run` preview can still run unattended). It's also command-line only: `ENABLE_DIST_UPGRADE` in the config file is ignored.

It follows the Debian release notes' procedure, using `apt-get` as they recommend for scripts, on Debian and Devuan, and on Ubuntu, Linux Mint and LMDE (see [Ubuntu and Linux Mint](#ubuntu-and-linux-mint)). Rolling suites (Debian testing and sid, Devuan ceres) don't have releases to upgrade between.

### Before anything changes

After refreshing the package lists, apt-up works out which release apt now targets, from apt's own view of your sources (both `.list` and deb822 `.sources`, pinning included), and checks the machine. It stops if:

- the sources still target the installed release, so there's nothing to upgrade to;
- the distro's own entries disagree, e.g. main points at the new release but security doesn't;
- the path isn't a supported one: Debian one release at a time, Ubuntu to the next release or LTS to the next LTS;
- dpkg reports an unfinished or broken earlier run (`dpkg --audit`);
- there isn't enough disk space.

It warns about:

- installed packages newer than anything in the new release (from backports or a PPA, say), which the upgrade can't move. Each comes with the `apt-get install --allow-downgrades` command to switch it to the release's version;
- other archives still on the old release (see below);
- held packages;
- running over SSH outside tmux/screen, where a dropped connection would interrupt dpkg.

It also lists every archive outside the distro's own (backports, PPAs, vendor repos), with the installed packages that come from each. Most third-party repos (XanMod, Liquorix, deb-multimedia, …) upgrade cleanly alongside the distro, so this list is information, not a hoop. It's there so a repo you added years ago for a single package, or one with nothing installed from it anymore, gets a look before the upgrade. Archives whose suite still names the old release are marked, since they won't follow the upgrade unless you point them at the new one.

Then it asks once, naming the transition:

```
[INFO] Release:  Debian GNU/Linux 13 (trixie) → forky
[INFO] Space:    1,840 MB to download, 4,210 MB more once installed; 33GB free on /
[INFO] Other archives in your sources (5):
         Debian Backports     trixie-backports   1 installed: libfoo1  ← still on trixie
         Docker               trixie             2 installed: docker-ce docker-ce-cli  ← still on trixie
         Google LLC           stable             nothing installed from it
         Spotify              stable             1 installed: spotify-client
         XanMod               releases           4 installed: linux-xanmod-x64v3 linux-image-6.17.9-x64v3-xanmod1 linux-headers-6.17.9-x64v3-xanmod1 +1 more
[WARNING] Marked archives won't follow the upgrade; point them at the new release where they offer it.
[INFO] Back up first, and read the release notes: https://www.debian.org/releases/forky/releasenotes

==> Upgrade trixie → forky? [y/N]
```

To run these checks without upgrading, use `--dry-run --dist-upgrade`; it exits `2` if a real run would stop (see [Exit Status](#exit-status)).

### The upgrade

1. Minimal upgrade: `apt-get upgrade --without-new-pkgs` (no new packages, no removals)
2. Full upgrade: `apt-get full-upgrade`

As the release notes point out, apt sometimes can't work out the full upgrade until the minimal upgrade has run. If so, the check before the prompt only warns, and the space and resolver check runs again between the two steps. If apt still can't work it out then, the run stops before the full upgrade, and you can resume once it's fixed (see [Interrupted upgrades](#interrupted-upgrades)).

The rest of the run (Flatpak, cache, kernel cleanup, firmware, hooks) then continues as usual. The new release's kernel usually brings a firmware sync with it.

Hooks see `IS_DIST_UPGRADE=true` during `--dist-upgrade` runs, so a `pre.d` hook can take a snapshot (Timeshift, btrfs, ZFS) only before release upgrades:

```bash
#!/bin/bash
# /etc/apt-up.d/pre.d/10-critical-snapshot
[ "${IS_DIST_UPGRADE:-false}" = "true" ] || exit 0
[ "${IS_DRY_RUN:-false}" = "true" ] && exit 0
timeshift --create --comments "before apt-up --dist-upgrade"
```

Naming it `NN-critical-*` aborts the run if the snapshot fails.

### Afterwards

A summary is printed at the very end of the run, so it doesn't scroll away:

```
╔════════════════════════════════════════════════════════════════╗
║                    Release upgrade summary                     ║
╚════════════════════════════════════════════════════════════════╝
[INFO] Upgraded trixie → forky: Debian GNU/Linux 14 (forky)
[IMPORTANT] Reboot soon: kernel 6.12.57+deb13-amd64 was loaded before the upgrade.
[WARNING] New config versions not installed (you kept yours); review and merge:
            /etc/ssh/sshd_config.dpkg-dist
[WARNING] Archives still on trixie: deb-multimedia
[WARNING] Left at versions newer than the new release's (built for the old one):
            libfoo1 2.0-1~bpo13+1 (available: 1.5-2)
[INFO] Installed but in no configured archive (2); remove what you don't need:
         python3.13 libbar2
[INFO] 2 packages are no longer needed: apt-get autoremove
[INFO] 14 removed packages left their config files behind; review with: apt list '?config-files'
```

If the upgrade fails partway, the summary says so instead and tells you not to reboot until it's finished.

### Interrupted upgrades

apt-up records the upgrade (`/var/lib/apt-up/release-upgrade.pending`) before changing anything and deletes the record only when the full upgrade succeeds. Run `--dist-upgrade` again after an interruption, whether a package failed, the connection dropped, or you hit Ctrl-C, and it picks up where it left off. That works even after `base-files` has already moved `/etc/os-release` to the new release, which would otherwise look like there's nothing left to upgrade:

```
[INFO] Release:  resuming trixie → forky (now reports: Debian GNU/Linux 14 (forky))
[WARNING] dpkg left packages unconfigured; resuming runs dpkg --configure -a first.

==> Resume the upgrade trixie → forky? [y/N]
```

Resuming runs `dpkg --configure -a` and `apt-get -f install`, then the upgrade steps again. Unfinished packages and broken dependencies are expected at this point, so they don't stop it. The summary covers config files from the whole upgrade, the first attempt included.

While an upgrade is unfinished, normal runs refuse to start. If your sources no longer point at the upgrade's target, `--dist-upgrade` asks you to point them back. If you've abandoned the upgrade and restored the old release yourself, delete the record.

An upgrade started outside apt-up (plain `apt full-upgrade`) leaves no record. If `/etc/os-release` already reports the new release and dpkg or apt report problems, apt-up gives you the commands to finish the upgrade by hand instead of saying there's nothing to do.

### Devuan

Devuan is handled like Debian, with its own archive and codenames: one release at a time (Daedalus → Excalibur → Freia), and the preflight links Devuan's upgrade guide for the target release. Upgrading to Devuan 6 Excalibur or later also requires a merged `/usr`, so apt-up stops and asks you to install `usrmerge` first if `/bin` is still a directory.

### Ubuntu and Linux Mint

The vendors' own upgraders (`do-release-upgrade`, `mintupgrade`) wrap the same sources change and full upgrade in more machinery. apt-up takes the plain route with the same checks as on Debian, and says what it leaves out:

- **Ubuntu:** `do-release-upgrade` also disables PPAs, which apt-up leaves to you and lists, and it applies per-release fixes from its `DistUpgradeQuirks` list. apt-up links that list in the preflight so you can see whether anything applies to the machine. The supported paths are enforced: to the next release, or from an LTS to the next LTS.
- **Linux Mint and LMDE:** a Mint release is identified by both codenames, Mint's own and its Ubuntu (or Debian) base, and is shown as e.g. `zena (noble)`. Mint's archive also carries its version (`v=22.3`), and the major number is the series.
  - **Point releases** (22.2 → 22.3) change only the Mint codename and stay in the same series. They're ordinary updates, like Debian point releases: change the codename and run apt-up as usual, or use `--dist-upgrade` for the checks and summary.
  - **Major releases** (22.3 → 23) change the series and the base together. apt-up stops if only one half moved, whether the Ubuntu entries were updated without Mint's or the other way round. It also stops if you skip a series. Mint supports major upgrades only from the last point release of a series.
  - Some third-party repos name their suites after Mint's codename rather than Ubuntu's (XanMod does). The archive list checks against both, so those are flagged too.
  - Where `mintupgrade` downgrades packages that are newer than the new release, apt-up lists them with the command to do it, and leaves the choice to you.

### Normal runs and new releases

A normal run won't change releases, and won't run on top of an unfinished release upgrade. If apt starts targeting a newer release than the installed one, the run stops with an error rather than letting `aptitude full-upgrade` do an unplanned release upgrade. That happens if you edited your sources but ran plain `apt-up`, or if your sources use a suite alias like `stable` and the alias moved to a new release. Run `--dist-upgrade` when you're ready, or name your current release instead of the alias. Linux Mint point releases are the exception, as above.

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
- Anything in `EXPORT_VARS` (see `/etc/apt-up.conf`) is exported to hooks, along with `IS_DRY_RUN=true` during dry runs and `IS_DIST_UPGRADE=true` during `--dist-upgrade` runs.

Hooks run in dry-run mode by default with `IS_DRY_RUN=true` exported — implement it in your hook to skip side effects gracefully. See [Dry-Run Mode > Hook Scripts](#hook-scripts) for full details.

## Exit Status

| Code | Meaning |
| ---- | ------- |
| `0`  | Success |
| `1`  | Error, or a real run aborted (failure hooks have run) |
| `2`  | `--dry-run` found a check that would stop a real run |

A dry run doesn't stop at a blocking check. It finishes the preview, lists what would have stopped a real run, then exits `2`. That makes it usable as a pre-check from cron, CI, or a fleet playbook, e.g. to check for a release upgrade without touching anything but package lists:

```bash
apt-up --dry-run --dist-upgrade --no-interactive --no-hooks \
       --no-flatpak --no-cache-clean --no-kernel-cleanup --no-firmware
```

## Files

| Path | Purpose |
| ---- | ------- |
| `/etc/apt-up.conf` | Configuration |
| `/etc/apt-up.d/{pre,post,fail}.d/` | Hook scripts |
| `/var/cache/linux-firmware/` | Shallow linux-firmware git clone |
| `/lib/firmware/updates/` | Installed upstream firmware (managed by apt-up) |
| `/var/lib/apt-up/` | State: installed firmware commit, kernels at last firmware sync, unfinished release upgrade |
| `/var/backups/apt-up/` | Archived configs (anything apt-up replaces or purges, under its original path plus a timestamp, including the `config/` of removed Flatpak app data) and firmware left by the old layout (root-only) |
| `/var/log/apt-up.log` | Log file (when `ENABLE_LOGGING=true`) |
| `/run/apt-up.lock` | Run lock |

## License

GNU General Public License v2.0 or later ([LICENSE](https://www.gnu.org/licenses/old-licenses/gpl-2.0.en.html)) - contributions must remain open-source.

## Contributing

You know the drill: fork, open an issue or submit a pull request. 

---

_A tool for maintaining Debian-based systems by Chris Wadge_
