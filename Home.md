# discloak

discloak plans, stages and keeps track of backups on BDXL discs (100/128 GB Blu-ray, but any optical or other
write-once medium works). It indexes your folders, works out which files still need a copy, fills discs as
full as possible, writes ready-to-burn disc folders, and remembers which file is on which disc, so you can find
and restore anything years later.

Everything is encrypted. One password protects the catalog and every disc. The password can be changed, there is
an optional recovery key, and the master key can be rotated. A disc shows nothing about its files - not their names,
sizes or number: they are laid into equal, encrypted 64 MiB packs. Each disc can also be read on its own, without
the catalog, with nothing but the password.

## Pages

**Start here**
- [Getting Started](Getting-Started): build, create the catalog, back up the first disc
- [Concepts](Concepts): the catalog, locations, pending files, discs, keys and the agent

**How-to guides** (step by step)
- [Backing Up](Guide-Backing-Up): the regular backup cycle, scan → plan → stage → burn → verify → burned
- [Restoring Files](Guide-Restoring): single files, whole folders, split files, one drive or several
- [Security: Password, Unlock, Recovery Key, Key Rotation](Guide-Security)
- [Appending to a Disc (multisession)](Guide-Appending): fill the free space of a burned disc later
- [Large Files (split across discs)](Guide-Large-Files)
- [Compression](Guide-Compression)
- [Several Copies](Guide-Copies): two or more copies of important locations, on different discs
- [Catalog Mirror](Guide-Mirror): a second, always current copy of the catalog on another drive
- [Maintenance](Guide-Maintenance): rescans, moved files, ignore rules, aliases, purge, settings, costs
- [Reading a Disc Back](Guide-Existing-Discs): record a discloak disc the catalog does not know (rebuilding a lost catalog, after a rollback)
- [Disaster Recovery](Guide-Disaster-Recovery): lost or damaged catalog, lost or damaged disc, forgotten password

**Reference**
- [Command Reference](Command-Reference): every command and option
- [Files and Formats](Files-and-Formats): what is in the catalog folder and on a disc
- [Troubleshooting and FAQ](Troubleshooting): exit codes, common messages, questions

Design background: [`discloak/ENCRYPTION.md`](https://github.com/oustish/discloak/blob/master/discloak/ENCRYPTION.md). Developer notes: [`discloak/HANDOFF.md`](https://github.com/oustish/discloak/blob/master/discloak/HANDOFF.md).
License: [PolyForm Shield 1.0.0](https://github.com/oustish/discloak/blob/master/LICENSE.md) - free to use for any purpose, not to build a competing product on
([what that means](https://github.com/oustish/discloak/blob/master/LICENSING.md)).

## In one minute

```
discloak init --recovery-key                            # once: a new encrypted catalog in .\catalog
discloak blanks add 10 --size 96882130944 --reserve 300MB --cost 45
discloak scan D:\Photos --name Photos                   # index (hash) a folder
discloak plan                                           # what would go where (changes nothing)
discloak stage E:\Staging --with-catalog                # write the next disc folder: E:\Staging\DISC-0001
   ... burn E:\Staging\DISC-0001 with your burning program (do not finalize it yet) ...
discloak verify DISC-0001 G:\                           # read the burned disc back and compare (--deep: decrypt too)
discloak burned DISC-0001                               # record it as burned
discloak restore D:\Recovered "holiday" --mount G:\     # later: get files back
```
