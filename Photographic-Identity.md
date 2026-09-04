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