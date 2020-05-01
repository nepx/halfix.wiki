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