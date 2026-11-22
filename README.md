# SM-T380 vendor inputs

From the Android source root, invoke `vendor/samsung/gta2swifi/extract-files.sh /absolute/path/to/staged-dump`.
The matching device checkout supplies the extractor and its per-component fixes.
See `device/samsung/gta2swifi/SOURCES.md` for the CUD3 and donor inputs.
Use a fresh checkout for each extraction. The wrapper preserves these instructions and notices.
Local extraction writes proprietary files and generates the Android build definitions.
