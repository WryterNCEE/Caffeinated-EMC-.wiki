# Updating Caffeinated EMC

**Help → Check for updates** looks for a newer release on GitHub. The program downloads nothing until you press **Download &amp; install side-by-side** and confirm.

## What the install does

1. The program downloads the `CaffeinatedEMC-x.y.z.zip` of the release. It compares the **SHA-256** of the file with the checksum that was published with the release. The program refuses and deletes a release without a checksum, or a download that does not agree.
2. The program unpacks the file as a **new folder beside this one**: `CaffeinatedEMC-0.3.0` comes into view adjacent to `CaffeinatedEMC-0.2.0`. The program does not change the version that you use now. That version stays as your rollback. It is still the same software that made its sessions.
3. Your data: if you use a shared `CAFFEINATED_DATA` folder, the new version uses that folder. If your CaffeinatedData is beside the exe, the program **copies** it into the new version. The original stays where it is. Sessions that you record in the new version will not show in the old version.

The install refuses to run during a test or calibration. It never overwrites a version folder that already exists.

## Before you switch

Run `caffeinated-selftest.exe` in the new folder (a read-only check). Then use **Launch new version**. If you use this build for accredited work, the release procedure of your lab (side-by-side comparison runs) applies before operators move to the build.

## Startup check

The *Check for updates when Caffeinated EMC starts* box is **off by default**. Thus an offline or locked-down bench PC makes no outbound calls. When the box is on, the check is quiet. A link shows in the status bar only when a newer version exists. **Skip this version** hides the link. The program offers only stable releases to a stable build. The program also offers pre-releases to a `-dev` build.

_Generated from the program's user guide. Do not edit this page; change the guide in the source._
