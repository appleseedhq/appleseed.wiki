### Introduction

The AsPaths file format (where As stands for appleseed) is a binary format designed to efficiently store light paths as traced by appleseed lighting engines (unidirectional path tracer, bidirectional path tracer, SPPM, etc.).

AsPaths files conventionally use the `.aspaths` file extension.

### File Layout

#### Conventions

- All offsets are zero-based (the first byte of the file is at offset 0).
- All offsets and lengths are expressed in bytes.
- All multi-byte fields are using the little-endian (Intel) convention.

#### High-Level Structure

A valid AsPaths file contains the following blocks, in this order:

1. A file header
2. An index
3. A name table
4. A collection of light paths

#### File Header

| Field Offset | Field Length | Field Type | Description                                         |
| :----------- | :----------- | :--------- | :-------------------------------------------------- |
| 0            | 7            | string     | File signature. Must be equal to `ASPATHS` (in capitals) for the file to be considered valid. |
| 7            | 2            | uint16     | File format version. Must be equal to 1. |
| 9            | 4            | uint32     | Number of paths stored in the file. |
| 13           | 2            | uint16     | Width (W) in pixels of the index. |
| 15           | 2            | uint16     | Height (H) in pixels of the index. |

#### Index

The *index* is a simple data structure that allows to map pixels of a rendered image to light paths that contributed to that pixel. The index is a 2D rectangular array of W \* H entries.

An entry in the index is a structure containing two fields:

1. The offset in the file of the first path for that pixel.
2. The number of paths for that pixel.

Layout of a **single** index entry:

| Field Offset | Field Length | Field Type | Description                                         |
| :----------- | :----------- | :--------- | :-------------------------------------------------- |
| N            | 8            | uint64     | Offset in the file of the first path for that pixel. |
| N + 8        | 2            | uint16     | Number of paths for that pixel. |

#### Name Table

In the absence of participating media, light path vertices lie on objects. Instead of storing object names for every vertices, object names are listed once in a *name table* and are then referenced by light path vertices. Names in the tables are numbered, starting from 0 (the first name is assigned number 0, the second name is assigned number 1, etc.) Path vertices then reference names by their number.

| Field Offset | Field Length | Field Type | Description                                         |
| :----------- | :----------- | :--------- | :-------------------------------------------------- |
| N            | 2            | uint16     | Number of names in the name table. |

Layout of a **single** name table entry:

| Field Offset | Field Length | Field Type | Description                                         |
| :----------- | :----------- | :--------- | :-------------------------------------------------- |
| N            | 2            | uint16     | Length (L) in characters of the name. |
| N + 2        | L            | char       | Name. |

#### Light Paths

A light path is made of a *light path header* and a collection of *light path vertices*.

| Field Offset | Field Length | Field Type | Description                                         |
| :----------- | :----------- | :--------- | :-------------------------------------------------- |
| N            | 4            | float      | Position in [Normalized Device Coordinates](https://github.com/appleseedhq/appleseed/wiki/Terminology#normalized-device-coordinates-ndc) of the intersection between this path and the camera's image (film) plane. This can also be understood as a floating point variant of the pixel coordinates for that path. |