# God Summoner File Formats Specification

This document provides detailed specifications of the known file formats used in the PC game **God Summoner**. There are three primary file types:

- [SM2 (`.sm` files)](#sm2-format)
- [SKI2 (`.skin` files)](#ski2-format)
- [SKEL (`.skel` files)](#skel-format)

Each section describes the file structure, including data types, sizes, and descriptions of each field.

---

## Common Data Types

Before diving into the file formats, familiarize yourself with the common data types used:

- **uint8_t**: Unsigned 8-bit integer (1 byte)
- **uint16_t**: Unsigned 16-bit integer (2 bytes)
- **uint32_t**: Unsigned 32-bit integer (4 bytes)
- **int32_t**: Signed 32-bit integer (4 bytes)
- **float**: 32-bit floating-point number (4 bytes)
- **char[n]**: Character array of length `n`
- **half**: 16-bit floating-point number (2 bytes)

---

## SM2 Format

### Overview

The SM2 format (`.sm` files) is used for static mesh data in God Summoner. It contains vertex data, mesh objects, and optional skeleton information.

### File Header

| Position (Bytes) | Size (Bytes) | Data Type   | Variable    | Description                    |
|------------------|--------------|-------------|-------------|--------------------------------|
| 0                | 4            | uint32_t    | `type`      | File identifier (`0x00534D32` for 'SM2') |
| 4                | 4            | uint32_t    | `version`   | Version number (`0x0105011B`) |
| 8                | 4            | uint32_t    | `num_verts` | Number of vertices             |
| 12               | 12           | float[3]    | `bb_min`    | Bounding box minimum (x, y, z) |
| 24               | 12           | float[3]    | `bb_max`    | Bounding box maximum (x, y, z) |
| 36               | 4            | float       | `draw_dist` | Draw distance (unused)         |
| 40               | 4            | uint32_t    | `unk001`    | Unknown (Padding)              |
| 44               | 4            | uint32_t    | `unk002`    | Unknown (Padding)              |
| 48               | 4            | uint32_t    | `verts_addr`| Offset to vertex buffer        |
| 52               | 4            | uint32_t    | `meshs_addr`| Offset to mesh objects         |
| 56               | 4            | uint32_t    | `bones_addr`| Offset to skeleton data        |

### Vertex Data

Each vertex entry is 20 bytes long.

| Position (Bytes) | Size (Bytes) | Data Type       | Variable     | Description                    |
|------------------|--------------|-----------------|--------------|--------------------------------|
| 0                | 8            | half[4]         | `position`   | Vertex position (x, y, z, w)   |
| 8                | 4            | half[2]         | `texcoord`   | Texture coordinates (u, v)     |
| 12               | 4            | uint8_t[4]      | `normal`     | Normal vector components       |
| 16               | 4            | uint8_t[4]      | `binormal`   | Binormal/tangent components    |

### Mesh Object

Represents a mesh with associated face buffers.

#### Mesh Header

| Position (Bytes) | Size (Bytes) | Data Type   | Variable    | Description                    |
|------------------|--------------|-------------|-------------|--------------------------------|
| 0                | 4            | uint32_t    | `name_len`  | Length of the mesh name        |
| 4                | `name_len`   | char[]      | `name`      | Mesh name string               |
| 4 + `name_len`   | 2            | uint16_t    | `unk003`    | Unknown (possibly padding)     |
| 6 + `name_len`   | 4            | uint32_t    | `max_index` | Maximum vertex index           |
| 10 + `name_len`  | 1            | uint8_t     | `unk004`    | Unknown (possibly padding)     |
| 11 + `name_len`  | 12           | float[3]    | `bb_max`    | Bounding box maximum           |
| 23 + `name_len`  | 12           | float[3]    | `bb_min`    | Bounding box minimum           |

#### Face Buffer

Each face buffer contains face indices and is variable in size.

| Position (Bytes) | Size (Bytes)     | Data Type       | Variable     | Description                    |
|------------------|------------------|-----------------|--------------|--------------------------------|
| Varies           | 4                | uint32_t        | `num_faces`  | Number of faces                |
| Varies           | `num_faces` * 6  | uint16_t[3][]   | `faces`      | Face indices (triangles)       |

---

## SKI2 Format

### Overview

The SKI2 format (`.skin` files) is used for skinned mesh data, including bone weights and IDs for skeletal animation.

### File Header

| Position (Bytes) | Size (Bytes) | Data Type   | Variable      | Description                    |
|------------------|--------------|-------------|---------------|--------------------------------|
| 0                | 4            | uint32_t    | `type`        | File identifier (`0x534B4932` for 'SKI2') |
| 4                | 4            | uint32_t    | `version`     | Version number                 |
| 8                | 2            | uint16_t    | `num_verts`   | Number of vertices             |
| 10               | 2            | uint16_t    | `verts_addr`  | Offset to vertex buffer        |
| 12               | 12           | float[3]    | `bb_min`      | Bounding box minimum           |
| 24               | 12           | float[3]    | `bb_max`      | Bounding box maximum           |
| 36               | 4            | float       | `draw_dist`   | Draw distance (unused)         |
| 40               | 4            | uint32_t    | `meshs_addr`  | Offset to mesh objects         |
| 44               | 4            | uint32_t    | `bones_addr`  | Offset to skeleton data        |

### Vertex Data

Each vertex entry is 32 bytes long.

| Position (Bytes) | Size (Bytes) | Data Type       | Variable     | Description                    |
|------------------|--------------|-----------------|--------------|--------------------------------|
| 0                | 8            | half[4]         | `position`   | Vertex position (x, y, z, w)   |
| 8                | 4            | half[2]         | `texcoord`   | Texture coordinates (u, v)     |
| 12               | 8            | half[4]         | `weight`     | Bone weights                   |
| 20               | 4            | uint8_t[4]      | `normal`     | Normal vector components       |
| 24               | 4            | uint8_t[4]      | `boneid`     | Bone IDs                       |
| 28               | 4            | uint8_t[4]      | `binormal`   | Binormal/tangent components    |

---

## SKEL Format

### Overview

The SKEL format (`.skel` files) contains skeletal hierarchy data used for rigging and animation.

### File Header

| Position (Bytes) | Size (Bytes) | Data Type   | Variable      | Description                    |
|------------------|--------------|-------------|---------------|--------------------------------|
| 0                | 10           | char[5]     | `type`        | File identifier (`"SKEL"`)     |
| 10               | 2            | uint16_t    | `unk010`      | Unknown                        |
| 12               | 4            | uint32_t    | `unk011`      | Unknown                        |
| 16               | 4            | float       | `unk012`      | Unknown                        |
| 20               | 4            | uint32_t    | `num_bones`   | Number of bones                |

### Bone Names

Following the header, the file contains bone names.

| Position (Bytes) | Size (Bytes)     | Data Type   | Variable      | Description                    |
|------------------|------------------|-------------|---------------|--------------------------------|
| Varies           | 4                | uint32_t    | `name_len`    | Length of bone name            |
| Varies           | `name_len`       | char[]      | `name`        | Bone name string               |

### Hierarchy Data

Each bone hierarchy entry is 12 bytes long.

| Position (Bytes) | Size (Bytes) | Data Type   | Variable      | Description                    |
|------------------|--------------|-------------|---------------|--------------------------------|
| Varies           | 4            | int32_t     | `index`       | Bone index                     |
| Varies           | 4            | int32_t     | `parent`      | Parent bone index              |
| Varies           | 4            | int32_t     | `unk017`      | Unknown                        |

---

## Skeleton Data in SM2 and SKI2 Files

### Bone Data Structure (SM2)

Each bone entry in SM2 is 36 bytes long.

| Position (Bytes) | Size (Bytes) | Data Type   | Variable    | Description                    |
|------------------|--------------|-------------|-------------|--------------------------------|
| 0                | 4            | char[4]     | `name`      | Bone name (4 characters)       |
| 4                | 12           | float[3]    | `position`  | Bone position (x, y, z)        |
| 16               | 16           | float[4]    | `rotation`  | Bone rotation quaternion (x, y, z, w) |
| 32               | 2            | uint16_t    | `unk006`    | Unknown (always 1?)            |
| 34               | 2            | uint16_t    | `unk007`    | Unknown (possibly flags)       |

### Bone Data Structure (SKI2)

Each bone entry in SKI2 is 32 bytes long.

| Position (Bytes) | Size (Bytes) | Data Type   | Variable    | Description                    |
|------------------|--------------|-------------|-------------|--------------------------------|
| 0                | 2            | uint16_t    | `boneid`    | Bone ID                        |
| 2                | 30           | half[16]    | `matrix`    | 4x4 Transformation matrix      |

---

## Notes on Data Interpretation

- **Half-Float Values**: Many values are stored as 16-bit half-floats. These need to be converted to standard 32-bit floats for use.
- **Bone Weights and IDs**: In skinned meshes, vertices have bone weights and IDs for skeletal animation.
- **Normals and Binormals**: The exact interpretation of normals and binormals is uncertain due to unknown encoding.
- **Padding and Unknown Fields**: Several unknown fields and padding areas exist due to insufficient sample data. Their purposes are not fully understood.
- **Compression**: Some files may be compressed using `lzo1x`. The provided specifications assume uncompressed data.

---

## Model Reading Overview

- **Vertex Buffer**: Read from the offset specified by `verts_addr`. Contains `num_verts` entries.
- **Mesh Objects**: Read from `meshs_addr`. Contains mesh names and face buffers.
- **Face Buffers**: Read until the end of the face buffer data is reached. Each buffer contains faces defined by indices.
- **Skeleton Data**: Read from `bones_addr`. May include bone hierarchy and transformation data.
- **Relation Blocks**: Meshes are associated with skeletons through bone IDs and weights in the vertex data.

---

*This specification is based on reverse engineering efforts and may not be complete or entirely accurate due to limited sample data.*
