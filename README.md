PES-VCS — Minimal Version Control System

Overview

PES-VCS is a lightweight version control system built as part of an Operating Systems lab. It implements the core ideas behind Git, including content-addressable storage, staging, and commit history.

Instead of storing differences between files, PES-VCS stores complete snapshots using SHA-256 hashing, ensuring integrity and deduplication.

---

Features

- Content-addressable storage
  
  - Every object is stored using SHA-256
  - Identical content is stored only once

- Object Types
  
  - Blob → file contents
  - Tree → directory structure
  - Commit → snapshot with metadata

- Index (Staging Area)
  
  - Tracks files before commit
  - Stores metadata like size, timestamp, hash

- Commit System
  
  - Creates snapshots of the project
  - Maintains history using parent references

---

Project Structure

.pes/
├── objects/          # All stored objects (blobs, trees, commits)
├── refs/
│   └── heads/
│       └── main      # Current branch pointer
├── index             # Staging area
└── HEAD              # Points to active branch

---

Supported Commands

Command| Description
"pes init"| Initialize repository
"pes add <file>"| Stage files
"pes status"| Show working directory status
"pes commit -m "msg""| Create a commit
"pes log"| Show commit history

---

Implementation Details

Object Storage ("object.c")

- Stores objects in ".pes/objects/"
- Uses SHA-256 hashing
- Ensures integrity by verifying hash during read

---

Tree Handling ("tree.c")

- Builds directory structure from index
- Serializes entries deterministically

---

Index ("index.c")

- Maintains list of staged files
- Stores file metadata and hash
- Supports load, save, and add operations

---

Commit System ("commit.c")

- Creates commit objects linking tree + parent
- Stores author, timestamp, message
- Updates HEAD reference

---

Build Instructions

make

---

Running Tests

Phase 1 (Object Storage)

make test_objects
./test_objects

Phase 2 (Tree)

make test_tree
./test_tree

Integration Test

make test-integration

---

Learning Outcomes

- Understanding of how Git internally stores data
- Implementation of hashing and deduplication
- Exposure to filesystem-based version control
- Managing object relationships (blob → tree → commit)

---

Author

Kashyap V P
SRN: PES2UG24CS218
