# BIPLAN-vscode

A Visual Studio Code extension providing basic syntax highlighting for the BIPLAN programming language to improve readability and efficiency.

![example](/example.png)

## Installation

This extension is not currently distributed on the Marketplace; build and install it locally using the following steps.

### Prerequisites

* [Visual Studio Code](https://visualstudio.com)
* [Node.js and npm](https://nodejs.org)

### Build and Install via VSIX

1. Open a terminal inside the cloned `BIPLAN-vscode` directory.
2. Package the extension via `npx`:
   ```bash
   npx @vscode/vsce package
   ```
3. Install the generated `.vsix` file:
   ```bash
   code --install-extension biplan-vscode-0.0.1.vsix
   ```
4. Restart VS Code or reload the window (`Ctrl+Shift+P` / `Cmd+Shift+P` -> **Developer: Reload Window**).

## Usage

Open any `.biplan` source file to automatically trigger syntax highlighting.

## Contribution

Contributions are welcome via pull requests or issues on the repository.
