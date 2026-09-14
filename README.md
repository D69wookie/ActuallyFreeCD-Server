# ActuallyFreeCD Server

ActuallyFreeCD Server is a free, server-based audio CD ripping application with a web interface. CDs are read, ripped, verified, and encoded directly on the server, so an active rip continues even if the browser disconnects.

## Features

- FLAC and MP3 encoding
- Fast, Automatic, and Secure ripping modes
- MusicBrainz metadata lookup
- CD-Text metadata with availability indication
- Manual metadata editing
- Album artwork lookup
- AccurateRip verification
- Drive offset support
- Persistent rip logs
- Browser reconnection to active rip sessions
- Optical drive eject control
- Retry of failed tracks
- Configurable runtime user and group for shared storage
- Automatic supplementary-group access for passed-through optical devices

## Container Image

The current container image is:

```text
ghcr.io/d69wookie/actuallyfreecd-server:1.0.2
```

The application listens on container port:

```text
8080
```

## Required Storage

ActuallyFreeCD Server writes ripped music and application data beneath:

```text
/music
```

Map a persistent host dataset or directory to `/music`.

Example:

```yaml
volumes:
  - /mnt/tank/music:/music
```

The application creates its own `.actuallyfreecd` directory beneath the music root for persistent application data such as drive settings and artwork.

## Optical Drive Access

ActuallyFreeCD Server requires access to both Linux device nodes associated with the optical drive:

- the optical block device, for example `/dev/sr0`
- the matching SCSI generic device, for example `/dev/sg8`

On TrueNAS or another Linux host, identify the matching device pair with:

```bash
lsscsi -g
```

A typical optical drive may use:

```text
/dev/sr0
/dev/sg8
```

Both devices should be passed into the container beneath `/hostdev`:

```yaml
devices:
  - /dev/sr0:/hostdev/sr0
  - /dev/sg8:/hostdev/sg8
```

ActuallyFreeCD Server uses `/sys` information to correlate the optical block device with its matching SCSI generic device.

At startup, the container checks the group ownership of exposed block and character devices beneath `DEVICE_ROOT`. The application user is added to the required supplementary device groups before the server starts. This allows ActuallyFreeCD to run as the configured application user while retaining access to the optical drive.

## Runtime User and Permissions

Version 1.0.2 uses a runtime user/group model intended to work cleanly with shared storage and TrueNAS Community applications.

The container performs its initial setup as root, creates or reuses the requested application UID/GID, discovers supplementary groups required for exposed optical devices, applies the configured umask, and then launches ActuallyFreeCD as the application user using `gosu`.

The default runtime identity is:

```text
UID 568
GID 568
```

On TrueNAS these normally correspond to the standard `apps` user and group.

The default umask is:

```text
002
```

### Environment Variables

| Variable | Purpose | Default / Typical Value |
| --- | --- | --- |
| `DEVICE_ROOT` | Root path used for passed-through optical devices | `/hostdev` |
| `MUSIC_ROOT` | Music output path inside the container | `/music` |
| `USER_ID` | UID used to run ActuallyFreeCD and own created files | `568` |
| `GROUP_ID` | Primary GID used to run ActuallyFreeCD and own created files | `568` |
| `UMASK` | Process umask applied before the server starts | `002` |

## Example Docker Compose

For a manual Docker installation on a Linux host:

```yaml
services:
  actuallyfreecd:
    image: ghcr.io/d69wookie/actuallyfreecd-server:1.0.2
    container_name: actuallyfreecd
    restart: unless-stopped
    ports:
      - "8080:8080"
    environment:
      DEVICE_ROOT: /hostdev
      MUSIC_ROOT: /music
      USER_ID: "568"
      GROUP_ID: "568"
      UMASK: "002"
    devices:
      - /dev/sr0:/hostdev/sr0
      - /dev/sg8:/hostdev/sg8
    volumes:
      - /mnt/tank/music:/music
```

Adjust the storage path, runtime UID/GID, and optical device names for your system.

## TrueNAS

ActuallyFreeCD Server is designed to run as a TrueNAS Community application as well as through a manual Docker deployment.

### Recommended TrueNAS Storage Setup

For the simplest TrueNAS installation, create the destination dataset **before** installing ActuallyFreeCD and select the **Apps** dataset preset.

1. Open **Datasets** in TrueNAS and select the pool where the ripped music will be stored.
2. Click **Add Dataset**.
3. Give the dataset a name such as `CD_Rips`.
4. Select **Apps** as the **Dataset Preset**.
5. Save the dataset.
6. During ActuallyFreeCD installation, select that dataset as the host path for **Music Storage**.

The TrueNAS Apps preset provides the ACL required for the standard TrueNAS application identity (UID 568) to write to the dataset. No manual UID/GID ACL entry is required when using this setup.

This configuration has been tested with ActuallyFreeCD 1.0.2 using a freshly created Apps-preset dataset. The application ripped directly to the new dataset without any manual permission changes. The same dataset was then shared using SMB, where ripped content could be renamed and folders could be created and deleted successfully.

### TrueNAS Application Setup

1. Create the destination music dataset using the **Apps** preset as described above.
2. Identify the optical drive and matching SCSI generic device using `lsscsi -g`.
3. Select the dataset as the host path for `/music`.
4. Pass both optical devices to the application beneath `/hostdev`.
5. Normally leave the application User ID and Group ID at the TrueNAS `apps` defaults (`568:568`).

ActuallyFreeCD does not require a separate configurable output group or post-rip ownership change. Files are created directly by the configured runtime identity, while TrueNAS dataset ACLs control access to the shared storage.

If an existing dataset is used instead of a new **Apps**-preset dataset, its ACL must allow the TrueNAS application identity (normally UID 568) to write to it.

The TrueNAS Community catalogue may temporarily contain an earlier application version while a newer server release is awaiting catalogue review and merge. The server repository and container image version shown above identify the current upstream release.

## Metadata

ActuallyFreeCD Server supports:

- MusicBrainz
- CD-Text
- Manual metadata entry

The metadata source is explicitly selectable. Detecting CD-Text does not automatically switch the selected metadata source. When a disc is loaded, the interface indicates whether CD-Text is available.

MusicBrainz and artwork lookup require internet access. CD-Text and manual metadata entry can still be used without MusicBrainz.

## AccurateRip

ActuallyFreeCD Server can verify ripped audio against AccurateRip when a matching disc is available in the AccurateRip database.

AccurateRip verification requires internet access.

## Failed Track Retry

If one or more tracks fail during a rip, ActuallyFreeCD identifies the failed tracks when the job completes. The **Retry Failed** function selects and retries only those failed tracks rather than requiring the entire disc to be ripped again.

## Browser Access

After the container starts, open:

```text
http://<server-ip>:8080
```

If a different host port is mapped to container port `8080`, use that host port instead.

For a TrueNAS Community installation, use the host port configured in the application settings.

## Releases

Project releases are published here:

https://github.com/D69wookie/ActuallyFreeCD-Server/releases

## Source

Source code:

https://github.com/D69wookie/ActuallyFreeCD-Server

## Licence and Third-Party Notices

See the repository's licence information and `THIRD_PARTY_NOTICES.txt` for applicable third-party software notices.
