# Disk Images

The emulator supports loading images from two different sources -- raw disk images and compressed chunks. The disk image geometry and BIOS translation modes are automatically detected. 

## Compressed Chunks (`async` driver)

This mode was designed specifically for use with Emscripten, to decrease bandwidth use and make it easier to load sections of files on demand. Disk images are split into 256 KB chunks and then compressed with `zlib`. Not only does it save bandwidth, it also saves disk space: my 2 GB Windows XP disk image compresses down to 760 MB. 

It's called an "asynchronous" driver because the chunks load asynchronously, via XHR. The native version also loads the chunks asynchronously by default. 

`tools/imgsplit.js` takes a disk image, chunks it up, compresses it, and emits a little bit of metadata for the disk driver to consume. Running `node tools/imgsplit.js os2.img` will produce a directory called `os2` which you can pass to Halfix:

```
[ata0-master]
inserted=1
type=hd
driver=async # This is not needed, the driver type is async by default
file=os2
```

To use them on Emscripten, pass the appropriate query parameter. For example, to set the first hard disk drive to `os2`, pass `?hda=os2`. 

## Raw images (`sync` driver)

Raw images are exactly what they sound like -- a large file containing the exact data that a physical hard drive or CD-ROM would contain. It's called a "sync" driver because accesses happen synchronously. Here's part of the configuration that I used to install Windows XP in Halfix: 

```
# "xp.img" is a 2 GB disk image
[ata0-master]
inserted=1
type=hd
driver=sync # or driver=raw
file=xp.img

# "xp.iso" is an iso file produced from a Windows XP installation CD-ROM
[ata0-slave]
inserted=1
type=cd
driver=sync
file=xp.iso
```

This is the only format where disks larger than 4 GB are supported at the moment. The largest disk that I've ever tried using in Halfix is 10 GB, for Windows 10. 

Loading raw disk images via `XMLHttpRequest` is not supported by the Emscripten version. They will need to be chunked up. However, you can feed the emulator a raw disk image using a file upload. 

**TODO: explain more about file uploads**

### Modifying Disk Images

Disk images are not modified by default. All writes are cached in memory and are discarded when you exit. This is a good option when you don't want your image to be corrupted by a sudden power-off or emulator bugs. In certain cases, like operating system installs, you definitely want your disk image to be writeable. Note that only raw disk images are writeable. 

To enable write, set the `ALLOW_READWRITE` macro in [src/drive.c](https://github.com/nepx/halfix/blob/master/src/drive.c) to `1`. This will allow changes to *all* disk images to be written back to the disk. 

TODO: make this a run-time option. 

## `inserted` vs `type`

`type` determines the type of drive attached to the IDE controller, either hard drive, CD-ROM, or nothing. Even if no media is inserted into the drive, the controller is still going to send responses back to the guest as if an (empty) drive was attached to the controller. If `type` is set to `none`, then the IDE controller will act as if there is no drive attached -- and all other options will be ignored. 

`inserted` simply determines whether the media is present or not. It does not determine whether the drive is attached to the controller or what kind of drive it is, only whether emulated media is present in the drive. Setting `inserted=0` is like ejecting a CD-ROM from a drive. 'inserted=1` is like inserting a CD-ROM into a drive. 

For instance, my installation of Windows NT expects a hard drive attached to `ata0-master` and a CD-ROM drive on `ata0-slave` or else it BSODs. Thus, my configuration file looks like this:

```
[ata0-master]
type=hd
inserted=1
file=disks/nt-chunks
[ata0-slave]
type=hd
inserted=0
# The following two lines are optional. You can leave them out if you want. 
driver=sync
file=disks/nt-install.iso
[ata1-master]
type=none
[ata1-slave]
type=none
```

This setup will simulate exactly two drives -- a hard drive and CD-ROM -- attached to `ata0-master` and `ata0-slave`. The CD-ROM drive is currently empty and has no media in it, but Windows NT can still detect that a CD-ROM drive is present. 