請依照以下步驟安裝 Docker Desktop 或 Podman Desktop：

1. 安裝 [Docker Desktop](https://www.docker.com/products/docker-desktop/) 或 [Podman Desktop](https://podman-desktop.io/)

2. 確認 Docker 或 Podman 已經成功安裝，並且可以正常運作。

   ```sh
   docker pull mcr.microsoft.com/devcontainers/dotnet:1-8.0
   ```

   💡 若使用 Podman 需要先在 VS Code 的使用者設定裡設定 `dev.containers.dockerPath` 為 `podman` 才能正常使用。請參見 [Alternate ways to install Docker](https://code.visualstudio.com/remote/advancedcontainers/docker-options#_podman) 文件。
