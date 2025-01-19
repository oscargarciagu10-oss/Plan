# System Cleaner

* A tool designed to find unnecessary files on the device.
* Targets residual data from uninstalled apps, temporary files, and log files.
* Filters determine which files are considered unnecessary.
* Supports both predefined and user-configurable filters for customization.

Common Targets:

* **Cache files**: Temporary data used by apps, often safe to delete.
* **Empty folders**: Leftovers from uninstalled apps or processes.
* **Log files**: Files created for debugging purposes that are no longer needed.

Examples

```bash
/storage/emulated/0/Android/data/eu.darken.sdmse/cache/tempfile.tmp
/data/logs/system_debug.log
/storage/emulated/0/Android/data/eu.darken.sdmse/files/emptyfolder/
```

## General filters

* **Description**: SD Maid 2/SE includes a set of predefined filters to identify common types of residual files.
* **Purpose**: These filters are optimized for typical scenarios, requiring minimal user input.
* **Examples**: Filters for detecting cache files, temporary files, and empty folders.

## Custom filter

* **Flexibility**: Users can create custom filters to target specific files or directories.
* **Configuration**: Custom filters can specify file names, extensions, or paths using patterns.
* **Examples**:
  * Remove files with specific extensions, e.g., `.bak`, `.old`.
  * Target specific app data directories for cleanup.