# Research: Key Decisions for ROS 2 Book Chapters

**Date**: 2025-12-07
**Spec**: [./spec.md](./spec.md)

This document records the key architectural and workflow decisions for generating the Docusaurus book on ROS 2.

---

### 1. Docusaurus Structure

- **Decision**: Use a single sidebar for the entire book, with categories for each module. The ROS 2 chapters will be a single category. MDX will be the preferred format to allow for interactive components in the future.
- **Rationale**: A single, unified sidebar provides a clearer navigation experience for the user than multi-doc sidebars. MDX offers more flexibility than standard Markdown.
- **Alternatives Considered**:
  - **Multi-doc sidebar**: Rejected as it can be confusing for a single, linear book.
  - **Standard Markdown**: Rejected as it limits the ability to add custom React components, a key feature of Docusaurus.

### 2. Spec-Kit Plus Organization

- **Decision**: Specs will be organized by book module. Each module will have its own feature branch and `spec.md`, which defines the chapters within that module.
- **Rationale**: This aligns the specification structure with the book's content structure, making it easier to manage dependencies and track progress.
- **Alternatives Considered**:
  - **Chapter-based specs**: Rejected as it would create too many small spec files and make it difficult to see the larger picture for a book module.

### 3. Deployment Strategy

- **Decision**: Deploy the Docusaurus site to GitHub Pages from the `main` branch using a GitHub Actions workflow.
- **Rationale**: This is the simplest and most common deployment strategy for Docusaurus projects. It requires minimal configuration.
- **Alternatives Considered**:
  - **Custom deployment branch (`gh-pages`)**: Rejected as it adds an extra branch to manage without providing significant benefits for this project.

### 4. Content Generation Workflow

- **Decision**: Use a hybrid approach. Spec-Kit Plus and Claude Code will be used to generate the initial draft of each chapter based on a detailed spec. The output will then be manually reviewed and edited for technical accuracy, clarity, and style.
- **Rationale**: This leverages the speed of AI generation while ensuring high-quality content through human oversight.
- **Alternatives Considered**:
  - **Fully automated generation**: Rejected as it risks technical inaccuracies and a less engaging writing style.
  - **Fully manual writing**: Rejected as it is too slow for a spec-driven workflow.

### 5. Asset Management

- **Decision**: Use Mermaid.js for diagrams directly within the MDX files. For static images, they will be stored in the `static/img` directory.
- **Rationale**: Mermaid allows diagrams to be version-controlled and edited as code, which fits the spec-driven development model. It is also well-supported by Docusaurus.
- **Alternatives Considered**:
  - **External image-only**: Rejected as it makes updating diagrams more difficult.
  - **Other diagramming tools**: Rejected in favor of Mermaid's native Docusaurus integration.

### 6. Testing Strategy

- **Decision**: A multi-layered testing strategy will be used:
  1.  **Build Validation**: The Docusaurus site will be built on every commit to `main` to ensure no broken links or formatting errors are introduced.
  2.  **Linting**: Markdown and MDX files will be linted for style consistency.
  3.  **Generation Workflow Test**: The Spec-Kit -> Claude Code -> Docusaurus workflow will be tested for reproducibility.
  4.  **Deployment Test**: The GitHub Pages deployment will be tested after every merge to `main`.
  5.  **Content Quality Checks**: Manual review against the success criteria defined in the `spec.md`.
- **Rationale**: This ensures both the technical integrity of the site and the quality of the content.
