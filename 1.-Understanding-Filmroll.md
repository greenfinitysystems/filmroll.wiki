## Photographic Identity

Filmroll creates a photographic Identity from camera metadata.

For FUJIFILM files, the Identity is constructed using:

- Camera body serial number
- Date/time of original capture
- FUJIFILM sequence information when available

A typical Identity looks like:

```text
2DA17223-20260724-060946
```

If the camera reports a sequence number, it can appear as:

```text
2DA17223-20260802-094007-2
```

This Identity is used to associate RAW, JPEG, TIFF and preview representations belonging to the same capture.

Filmroll treats this as a practical photographic identity; it is not intended as a mathematically guaranteed globally unique identifier.

## Archives

An **Archive** is the physical folder managed by Filmroll. It contains your imported photographs and the Filmroll archive file.

A newly created archive has this general structure:

```text
FILMROLL-YYYYMMDDHHMMSS/
├── 1-raw/
├── 2-tif/
├── 3-jpg/
├── 4-low/
└── 9-bin/
    ├── raw/
    ├── tif/
    └── jpg/
```

The archive's database is stored as:

```text
Filmroll.far
```

The `.far` file contains the catalogue, metadata and Filmroll-specific review information.

## Stacks

A **Stack** represents one photographic capture.

A Stack can contain:

- RAW (`.RAF`)
- JPEG (`.JPG` / `.JPEG`)
- TIFF (`.TIF` / `.TIFF`)
- Filmroll preview (`LOW`)

For example, a RAW and JPEG recorded by the camera for the same capture are kept together rather than treated as unrelated photographs.