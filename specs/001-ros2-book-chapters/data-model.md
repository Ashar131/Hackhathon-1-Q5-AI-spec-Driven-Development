# Data Model: Docusaurus Book Structure

**Date**: 2025-12-07
**Spec**: [./spec.md](./spec.md)

This document defines the data entities for the Docusaurus book.

---

### 1. Book

Represents the entire collection of documentation.

- **Attributes**:
  - `title`: The main title of the book.
  - `modules`: A collection of `Module` entities.

### 2. Module

A logical grouping of chapters, such as "ROS 2 Fundamentals" or "Digital Twins".

- **Attributes**:
  - `title`: The title of the module.
  - `chapters`: An ordered list of `Chapter` entities.

### 3. Chapter

A single Markdown file representing a chapter in the book.

- **Attributes**:
  - `id`: A unique identifier (e.g., `01-intro-to-ros2`).
  - `title`: The full title of the chapter.
  - `content`: The Markdown/MDX content of the chapter.
  - `path`: The file path to the chapter's `.md` file.

### 4. Code Snippet

A block of code embedded within a chapter.

- **Attributes**:
  - `language`: The programming language of the snippet (e.g., `python`).
  - `code`: The raw code content.
  - `caption`: An optional description of the code snippet.

### 5. Diagram

A Mermaid.js diagram embedded within a chapter.

- **Attributes**:
  - `type`: The type of Mermaid diagram (e.g., `graph TD`, `sequenceDiagram`).
  - `definition`: The Mermaid syntax for the diagram.
  - `caption`: An optional description of the diagram.
