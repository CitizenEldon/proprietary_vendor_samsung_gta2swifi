# Vendor build definitions for the SM-T380

This branch contains the generated Android build definitions. Supply the proprietary libraries, configurations and firmware locally before building. The matching device repository lists each donor in SOURCES.md and the component proprietary-files.txt files. Use inputs you are entitled to use.

From the Android source root, stage the listed CUD3 SYSTEM, BL firmware and donor files at their listed source paths. Then run the device extractor against that directory.

```sh
(cd device/samsung/gta2swifi && ./extract-files.py /absolute/path/to/staged-dump)
```

The extractor supplies the local proprietary/ directory and regenerates the build definitions. The blobs retain their original terms. See NOTICE for the known input notices.
