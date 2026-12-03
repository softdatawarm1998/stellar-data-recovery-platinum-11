<h1 align="center">Stellar Data Recovery Platinum 11 - Complete Data Recovery and Repair Suite on Windows 10/11</h1>

<p align="center"><i>Stellar Data Recovery Platinum 11 is a data recovery suite from Stellar Information Technology that recovers deleted files, repairs RAW drives, restores lost partitions, and rescues mailbox data on Windows. It is built for home users and small offices that need to get files back without sending a drive to a professional lab.</i></p>

<p align="center"><img src="https://img.shields.io/badge/Status-Working-44cc11?style=flat&labelColor=24292e" alt="Status Working">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-1668b0?style=flat&logo=windows&logoColor=white&labelColor=24292e" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-7c3aed?style=flat&labelColor=24292e" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-4c9a2a?style=flat&labelColor=24292e" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Release-2026-f59e0b?style=flat&labelColor=24292e" alt="Release 2026"></p>

<p align="center"><img src="./assets/cover.png" alt="Stellar Data Recovery Platinum 11 on Windows, reference page banner" width="100%"></p>

<p align="center">
  <a href="https://softdatawarm1998.github.io/stellar-data-recovery-platinum-11/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## About Stellar Data Recovery Platinum 11

Stellar Data Recovery Platinum 11 is a commercial data recovery application from Stellar Information Technology, a vendor that has sold recovery tools for Windows for more than two decades. It bundles several recovery modules into one installer: deleted file recovery, RAW drive repair, lost partition restoration, and mailbox recovery, which separates it from single-purpose undelete utilities that stop at the recycle bin. The Platinum edition includes the full module set rather than the trimmed file-only recovery found in the cheaper editions.

The program was built for the everyday Windows situations where data goes missing: an accidental delete, a formatted external drive, a partition table corrupted after a failed resize, or a mailbox that will not open after a crash. It runs alongside your normal backup and antivirus tools rather than replacing them, and it works on internal drives, USB sticks, memory cards, and external hard disks. Scans can run while the rest of the machine stays usable, and recovered files are written to a separate destination so nothing overwrites the evidence.

## Requirements

| Spec | Minimum | Recommended |
|---|---|---|
| OS | Windows 10 (64-bit) | Windows 11 (64-bit) |
| CPU | Intel or AMD dual-core 2 GHz | Quad-core 2.5 GHz or faster |
| RAM | 4 GB | 8 GB or more |
| GPU or network | Any display adapter, internet for activation | DirectX 11 capable adapter, broadband |
| Storage | 500 MB free for install plus space to hold recovered files | SSD with free space at least twice the size of the source drive |
| Product-specific | Administrator rights to scan raw sectors | Second drive or external disk as recovery destination |

## What It Does

* Scans drives sector by sector to locate files that the file system no longer lists.
* Recovers deleted documents, photos, videos, audio, and email files from internal and external media.
* Repairs RAW partitions that Windows reports as unformatted or inaccessible.
* Restores lost, deleted, or resized partitions and rebuilds their file tables.
* Extracts mailboxes from Outlook PST and OST files that fail to open in Outlook.
* Previews recoverable files before you commit to a full recovery run.
* Saves scans as recoverable sessions so a long scan does not have to be repeated.

## Why It's Useful

The obvious case is the accidental delete: someone clears a folder, empties the recycle bin, and only then realizes the folder held the only copy of a project. Stellar Data Recovery Platinum 11 reads the drive at a low level and finds the file contents even after the directory entry is gone, which is something Windows itself cannot do once the bin is emptied.

The harder case is a drive that will not mount. Windows shows a dialog offering to format it, and formatting would destroy the very data you want back. The RAW recovery module reads that drive without formatting it and pulls files off as they are, which is often the difference between losing a photo archive and keeping it.

Partitions go missing for less dramatic reasons too: a failed resize in Disk Management, a cloning tool that wrote a bad table, or a USB stick pulled during a write. The partition recovery module rebuilds the table and makes the volume visible again. On the email side, PST and OST files corrupt after crashes and power cuts, and Outlook refuses to open them. The mailbox module extracts the messages directly, so years of correspondence stay readable even when Outlook will not touch the file.

## Getting Started

1. Download the installer from the vendor page and run it, accepting the administrator prompt so the app can read raw disk sectors.
2. Launch Stellar Data Recovery Platinum 11 and choose the module you need from the home screen, such as Data Recovery or Partition Recovery.
3. Select the drive or partition to scan and pick the file types you want to look for, or leave all types selected for a full scan.
4. Set the recovery destination to a different drive than the one being scanned, using the destination field on the scan screen.
5. Start the scan, wait for it to finish, use the preview pane to confirm the files are intact, then click Recover to write them to the destination.

## Common Tasks

**Recover deleted files from a USB stick.** Pick Data Recovery on the home screen, select the USB drive from the list, and press Scan. When the scan finishes, expand the file tree, tick the files you want, and press Recover with an output folder on your internal disk.

**Repair a RAW external hard drive.** Choose the RAW recovery module, select the drive Windows labels as RAW, and let the scan map the file system. Preview the results and recover them to a second drive before reformatting the original.

**Restore a lost partition.** Open Partition Recovery, select the physical disk that held the partition, and run the scan. The tool lists found partitions with their sizes and file systems, and you pick the one to restore.

**Extract mail from a corrupt PST file.** Open the mailbox recovery module, point it at the PST or OST file, and let it parse the store. When the folder tree appears, select the mailboxes and save them to a new PST or to individual message files.

## FAQ

### Does Stellar Data Recovery Platinum 11 write anything to the drive being scanned?
No, the scan is read-only. Recovered files are written to the destination you choose, which should be a different drive from the source.

### Can it recover files from an SSD after TRIM has run?
Usually not, because TRIM tells the SSD to erase the blocks outright. Recovery from SSDs works best when attempted immediately after the delete and before the drive has had time to trim.

### Does the Platinum edition cover mailbox recovery that the cheaper editions lack?
Yes, mailbox recovery for PST and OST files is part of the Platinum module set. The Standard and Professional editions focus on file and partition recovery.

### Can a scan be paused and resumed later?
Yes, saved scan results can be reloaded from the app, so a long scan of a large drive does not have to run again from the start.

## Notes

Stellar Data Recovery Platinum 11 is a commercial product of Stellar Information Technology. Windows, Outlook, and related marks belong to Microsoft. Edition contents and pricing are set by the vendor and may change between releases.