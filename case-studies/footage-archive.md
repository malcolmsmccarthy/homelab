# Serving the camera-footage archive after a disk moved

*From the lab's project notes of 2026-10-06 and 2026-10-07.*

The NVR (Frigate) records the lab's cameras. An archive website serves scrub tracks (low-frame-rate copies for
drag-scrubbing), hourly contact sheets and recording segments, with an off-site copy in cloud object storage. An AI
agent session in the Claude Science app measured and made the changes; I directed the work.

## Problem

- On 2026-09-27 two SSDs, one of them the site's cache disk, moved from the old web host into the Proxmox host. The old
  host's mount entry had `nofail`, so its mount point silently became an empty directory.
- The site kept running without its local scrub tracks and contact sheets.
- The hourly scrub-track builder depended on a network mount of a share that no longer existed, so systemd refused to
  start it: 52 failures in 26 hours.
- It came to light on 10-06, when the agent proposed wiping the "unmounted" SSD and I stopped it: the website used that
  disk.

## What was found

- The disk held 114 GB of scrub tracks, 208 GB of segments and 49 GB of unidentified recordings from May.
- Rebuilding the scrub tracks from the off-site copy would have broken the storage account's daily download cap, so
  wiping the disk would have destroyed them.
- The site was degraded, not down: nginx fell back to the off-site backends.
- The agent's first plan, exporting the disk over the network back to the old host, would have rebuilt the cross-host
  dependency that had just failed silently for nine days. I asked why the data should go there at all, and everything
  footage-related moved to the Proxmox host instead.

## What changed

- **10-06:** the disk mounted on the Proxmox host (fstab backed up, the new line asserted once, the diff shown),
  `nofail` kept so a missing disk cannot block the hypervisor's boot.
- **10-06:** a new unprivileged container for the archive, with the cache bind-mounted read-only; HTTPS under its own
  mesh-VPN name; local disk first, the off-site copy underneath; the storage credential moved to a file only the
  service user can read; a login gate in front of every path.
- **10-07:** the browse and live-view pages ported.
- **10-07:** on my word, the May recordings (from an earlier NVR install, with no off-site copy) were deleted, behind
  guards on the disk's ID, the folders, the file counts and open files.

## Result

- A 1 MiB range request of a real scrub track took 0.021 s.
- All four cases measured: a local hit, off-site hits for a scrub track and a same-day segment, and a 404 for a missing
  file.
- Every content path redirects to the login.
- The deletion freed exactly the 52,097,576,960 bytes the folders held; the 930 scrub-track files were untouched.

## Lessons

- `nofail` keeps a boot alive but turns a missing disk into a silent empty directory. Something has to check the mount.
- In nginx, `return` runs in the rewrite phase, before `auth_request` in the access phase, so a placeholder
  `return 200` at `/` walked straight past the login gate during the build. A real file replaced it.
- A file sent through an agent's command output was cut off at about 64 KB without any error; only a digest check
  caught it. Check transfers by digest.
- Read the live config before claiming what it does; the first claim about the fallback came from config nobody had
  read.
