## 安裝 Docker Desktop 或 Podman Desktop

請依照以下步驟安裝 Docker Desktop 或 Podman Desktop：

1. 安裝 [Docker Desktop](https://www.docker.com/products/docker-desktop/) 或 [Podman Desktop](https://podman-desktop.io/)

2. 確認 Docker 或 Podman 已經成功安裝，並且可以正常運作。

   ```sh
   docker pull mcr.microsoft.com/devcontainers/dotnet:1-8.0
   ```

   💡 若使用 Podman 需要先在 VS Code 的使用者設定裡設定 `dev.containers.dockerPath` 為 `podman` 才能正常使用。請參見 [Alternate ways to install Docker](https://code.visualstudio.com/remote/advancedcontainers/docker-options#_podman) 文件。

## 安裝 Visual Studio Code 與擴充套件

1. 安裝 [Visual Studio Code](https://code.visualstudio.com/) 最新版

2. 安裝 [Remote Development](https://marketplace.visualstudio.com/items?itemName=ms-vscode-remote.vscode-remote-extensionpack) 擴充套件

   我們大概只要安裝這個 VS Code 擴充套件，就可以讓我們在容器中開發了。

## 驗證安裝

在安裝好上述軟體後，請先確認是否可以正常運作：

1. 建立一個**空資料夾**，並用 Visual Studio Code 開啟該資料夾

2. 執行 **Dev Containers: Add Dev Container Configuration Files...** 命令 (`remote-containers.createDevContainerFile`)

   按下 `F1` 鍵，然後輸入 `Dev Containers: Add Dev Container Configuration Files` 命令，選擇「Add Development Container Configuration Files」。

   選擇 [C# (.NET)](https://github.com/devcontainers/templates/tree/main/src/dotnet) 範本

   安裝 [Node.js (via nvm), yarn and pnpm (node)](https://github.com/devcontainers/features/tree/main/src/node) 功能 (Features)

   > 💡 備註: Dev Container 的 Features 只是在容器啟動後，額外執行安裝工具的命令而已。

   > 💡 備註: Codex CLI 需要 Node 22 為執行環境。

3. 執行 **Dev Containers: Rebuild and Reopen in Container** 命令 (`remote-containers.rebuildAndReopenInContainer`)

   走完這個步驟後，你將會進入一個容器中，透過 Terminal > New Terminal 命令 (`workbench.action.terminal.new`) 開啟一個新的終端機視窗，就可以發現你已經進入一個 Linux Shell 環境。
