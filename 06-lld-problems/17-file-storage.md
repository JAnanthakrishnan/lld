# In-Memory File Storage System

> Design a simplified in-memory file system (like Dropbox/Google Drive) supporting files, directories, CRUD operations, path resolution, search, and access control — a classic Composite pattern problem.

---

## Problem Statement

Design an in-memory file storage system supporting hierarchical directories, file CRUD operations, path-based navigation, search by name pattern, and permission-based access control.

**Core Constraints:**
- Tree-structured filesystem with a root directory `/`
- Files hold byte content; directories hold children
- Path resolution via string splitting (`/docs/notes.txt`)
- Search by name pattern (glob-style)
- Permission model: READ, WRITE, ADMIN per user per entity
- No persistence — purely in-memory

---

## Requirements

### Functional
1. Create, read, update, delete files and directories
2. Hierarchical directory tree with root `/`
3. Resolve string paths to filesystem entities
4. Move and copy files/directories
5. Search by name pattern (recursive)
6. Per-user permissions (READ, WRITE, ADMIN) on any entity
7. Get file size; list directory contents

### Non-Functional
- O(k) path resolution where k = depth
- O(n) search where n = total entities
- Extensible for metadata, versioning, sharing
- Thread-safe considerations noted but not implemented (Tier 3)

---

## Class Diagram

```mermaid
classDiagram
    class FileType {
        <<enumeration>>
        FILE
        DIRECTORY
    }

    class Permission {
        <<enumeration>>
        READ
        WRITE
        ADMIN
    }

    class FileSystemEntity {
        <<abstract>>
        +str name
        +Directory parent
        +datetime created_at
        +datetime modified_at
        +dict~str, Permission~ permissions
        +get_path() str
        +has_permission(user, perm) bool
        +grant(user, perm)
    }

    class File {
        +bytes content
        +size: int
        +read() bytes
        +write(data: bytes)
    }

    class Directory {
        +dict~str, FileSystemEntity~ children
        +add_child(entity)
        +remove_child(name)
        +get_child(name) FileSystemEntity
        +list_children() list
    }

    class FileSystem {
        +Directory root
        +create_file(path, content, user) File
        +create_directory(path, user) Directory
        +delete(path, user)
        +move(src, dst, user)
        +copy(src, dst, user)
        +get(path) FileSystemEntity
        +find(pattern) list
    }

    FileSystemEntity <|-- File
    FileSystemEntity <|-- Directory
    Directory "1" o-- "*" FileSystemEntity : children
    FileSystem "1" *-- "1" Directory : root
    FileSystemEntity --> Permission
    FileSystemEntity --> FileType
```

---

## Implementation

```python
from __future__ import annotations
from abc import ABC, abstractmethod
from dataclasses import dataclass, field
from datetime import datetime
from enum import Enum, auto
from fnmatch import fnmatch
from copy import deepcopy


# ── Enums ──────────────────────────────────────────────

class FileType(Enum):
    FILE = auto()
    DIRECTORY = auto()

class Permission(Enum):
    READ = auto()
    WRITE = auto()
    ADMIN = auto()


# ── Base Entity ────────────────────────────────────────

@dataclass
class FileSystemEntity(ABC):
    name: str
    parent: Directory | None = field(default=None, repr=False)
    created_at: datetime = field(default_factory=datetime.now)
    modified_at: datetime = field(default_factory=datetime.now)
    _permissions: dict[str, Permission] = field(default_factory=dict)

    @property
    @abstractmethod
    def file_type(self) -> FileType: ...

    def get_path(self) -> str:
        parts: list[str] = []
        node: FileSystemEntity | None = self
        while node and node.parent is not None:
            parts.append(node.name)
            node = node.parent
        return "/" + "/".join(reversed(parts))

    def has_permission(self, user: str, perm: Permission) -> bool:
        granted = self._permissions.get(user)
        if granted is None:
            return False
        return granted.value >= perm.value  # ADMIN > WRITE > READ

    def grant(self, user: str, perm: Permission) -> None:
        self._permissions[user] = perm
        self.modified_at = datetime.now()


# ── File ───────────────────────────────────────────────

@dataclass
class File(FileSystemEntity):
    _content: bytes = b""

    @property
    def file_type(self) -> FileType:
        return FileType.FILE

    @property
    def size(self) -> int:
        return len(self._content)

    def read(self) -> bytes:
        return self._content

    def write(self, data: bytes) -> None:
        self._content = data
        self.modified_at = datetime.now()


# ── Directory (Composite) ─────────────────────────────

@dataclass
class Directory(FileSystemEntity):
    children: dict[str, FileSystemEntity] = field(default_factory=dict)

    @property
    def file_type(self) -> FileType:
        return FileType.DIRECTORY

    def add_child(self, entity: FileSystemEntity) -> None:
        if entity.name in self.children:
            raise FileExistsError(f"'{entity.name}' already exists in {self.get_path()}")
        entity.parent = self
        self.children[entity.name] = entity
        self.modified_at = datetime.now()

    def remove_child(self, name: str) -> FileSystemEntity:
        if name not in self.children:
            raise FileNotFoundError(f"'{name}' not found in {self.get_path()}")
        entity = self.children.pop(name)
        entity.parent = None
        self.modified_at = datetime.now()
        return entity

    def get_child(self, name: str) -> FileSystemEntity:
        if name not in self.children:
            raise FileNotFoundError(f"'{name}' not found in {self.get_path()}")
        return self.children[name]

    def list_children(self) -> list[str]:
        return sorted(self.children.keys())


# ── FileSystem Facade ─────────────────────────────────

class FileSystem:
    def __init__(self) -> None:
        self.root = Directory(name="")

    # ── path resolution ──
    def _resolve(self, path: str) -> FileSystemEntity:
        if path == "/":
            return self.root
        parts = [p for p in path.strip("/").split("/") if p]
        node: FileSystemEntity = self.root
        for part in parts:
            if not isinstance(node, Directory):
                raise NotADirectoryError(f"'{node.name}' is not a directory")
            node = node.get_child(part)
        return node

    def _resolve_parent(self, path: str) -> tuple[Directory, str]:
        parts = [p for p in path.strip("/").split("/") if p]
        if not parts:
            raise ValueError("Cannot operate on root")
        name = parts[-1]
        parent = self._resolve("/" + "/".join(parts[:-1]))
        if not isinstance(parent, Directory):
            raise NotADirectoryError(f"'{parent.name}' is not a directory")
        return parent, name

    # ── CRUD ──
    def create_file(self, path: str, content: bytes, user: str) -> File:
        parent, name = self._resolve_parent(path)
        f = File(name=name, _content=content)
        f.grant(user, Permission.ADMIN)
        parent.add_child(f)
        return f

    def create_directory(self, path: str, user: str) -> Directory:
        parent, name = self._resolve_parent(path)
        d = Directory(name=name)
        d.grant(user, Permission.ADMIN)
        parent.add_child(d)
        return d

    def get(self, path: str) -> FileSystemEntity:
        return self._resolve(path)

    def delete(self, path: str, user: str) -> None:
        parent, name = self._resolve_parent(path)
        entity = parent.get_child(name)
        if not entity.has_permission(user, Permission.ADMIN):
            raise PermissionError(f"'{user}' lacks ADMIN on '{path}'")
        parent.remove_child(name)

    # ── move / copy ──
    def move(self, src: str, dst: str, user: str) -> None:
        src_parent, src_name = self._resolve_parent(src)
        entity = src_parent.get_child(src_name)
        if not entity.has_permission(user, Permission.WRITE):
            raise PermissionError(f"'{user}' lacks WRITE on '{src}'")
        dst_parent, dst_name = self._resolve_parent(dst)
        src_parent.remove_child(src_name)
        entity.name = dst_name
        dst_parent.add_child(entity)

    def copy(self, src: str, dst: str, user: str) -> FileSystemEntity:
        entity = self._resolve(src)
        if not entity.has_permission(user, Permission.READ):
            raise PermissionError(f"'{user}' lacks READ on '{src}'")
        clone = deepcopy(entity)
        dst_parent, dst_name = self._resolve_parent(dst)
        clone.name = dst_name
        dst_parent.add_child(clone)
        return clone

    # ── search ──
    def find(self, pattern: str, root: Directory | None = None) -> list[str]:
        results: list[str] = []
        start = root or self.root

        def _walk(node: FileSystemEntity) -> None:
            if fnmatch(node.name, pattern):
                results.append(node.get_path())
            if isinstance(node, Directory):
                for child in node.children.values():
                    _walk(child)

        _walk(start)
        return results
```

---

## Design Patterns Used

| Pattern | Where | Why |
|---------|-------|-----|
| **Composite** | `FileSystemEntity` → `File` / `Directory` | Uniform treatment of files and directories in a tree |
| **Facade** | `FileSystem` | Single entry point hiding path resolution and tree manipulation |
| **Template Method** | `get_path()`, `has_permission()` in base class | Shared behavior with subclass-specific `file_type` |

---

## Key Tradeoffs

- **In-memory only** — fast and simple but no durability; follow-up adds persistence layer behind a repository interface
- **Coarse permission model** — single `Permission` per user per entity (ADMIN > WRITE > READ hierarchy) is simple but lacks ACL inheritance down the tree
- **`deepcopy` for copy** — correct but O(n) for large subtrees; a CoW (copy-on-write) approach would defer cost

---

## Follow-ups

| Question | Short Answer |
|----------|--------------|
| How would you add file versioning? | Store a `list[bytes]` of snapshots per `File`; expose `get_version(n)` and cap history size |
| How to handle concurrent access? | `threading.Lock` per entity or a read-write lock (`RWLock`) on the tree for safe concurrent reads |
| How to support symlinks? | Add a `SymLink(FileSystemEntity)` that holds a target path and resolves lazily during path traversal |
| How to inherit permissions down a directory tree? | Walk up to root in `has_permission()`; grant access if any ancestor grants it (ACL inheritance) |
| How to add disk-backed persistence? | Introduce a `StorageBackend` ABC with `save/load`; serialize the tree to JSON/protobuf on mutation |
