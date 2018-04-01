### Introduction

The AsPaths file format (where As stands for appleseed) is a binary format designed to efficiently store light paths as traced by appleseed lighting engines (unidirectional path tracer, bidirectional path tracer, SPPM, etc.).

AsPaths files conventionally use the `.aspaths` file extension.

### File Layout

Conventions:
- All offsets are zero-based (the first byte of the file is at offset 0).
- All offsets and lengths are expressed in bytes.
- All multi-byte fields are using the little-endian (Intel) convention.

| Field Offset | Field Length | Field Type | Description                                         |
| :----------- | :----------- | :--------- | :-------------------------------------------------- |
| 0            | 7            | String     | File signature. Must be equal to `ASPATHS` (in capitals) for the file to be considered valid. |
| 7            | 2            | uint16     | File format version. 
