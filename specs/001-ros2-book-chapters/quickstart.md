# Quickstart: Docusaurus Book Setup and Deployment

**Date**: 2025-12-07
**Spec**: [./spec.md](./spec.md)

This guide provides instructions for setting up the Docusaurus environment, generating content, and deploying the book.

---

### 1. Prerequisites

- Node.js (v18 or later)
- Yarn (or npm)
- An active Spec-Kit Plus and Claude Code subscription.

### 2. Local Setup

1.  **Clone the repository**:
    ```bash
    git clone <repository-url>
    cd <repository-name>
    ```

2.  **Install dependencies**:
    ```bash
    yarn install
    ```

3.  **Start the development server**:
    ```bash
    yarn start
    ```
    This will open the Docusaurus site in your browser at `http://localhost:3000`. The site will automatically reload as you make changes to the Markdown files in the `docs` directory.

### 3. Content Generation Workflow

1.  **Create a feature specification**: Define the chapters and content to be generated in a `spec.md` file using the `/sp.specify` command.

2.  **Generate content**: Use the Spec-Kit Plus and Claude Code toolchain to generate the chapter drafts from the specification. This process is outside the scope of this quickstart.

3.  **Place content**: Move the generated Markdown files into the appropriate subdirectory within the `docs` folder.

4.  **Update sidebar**: If new chapters are added, update the `sidebar.js` file to include them in the navigation.

### 4. Build and Deployment

1.  **Build the site**:
    ```bash
    yarn build
    ```
    This will create a `build` directory with the static HTML, CSS, and JavaScript files for the site.

2.  **Deployment**:
    The site is automatically deployed to GitHub Pages when changes are merged into the `main` branch. A GitHub Actions workflow handles the build and deployment process.

### 5. Validation

- **Local validation**: Before committing changes, run the build command (`yarn build`) to ensure the site builds without errors.
- **Automated validation**: The GitHub Actions workflow will fail if the build process encounters any errors, preventing a broken site from being deployed.
