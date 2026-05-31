FROM mcr.microsoft.com/devcontainers/base:ubuntu-24.04

# OSビルド・実行に必要なネイティブツール
#   - qemu-system-x86 : qemu-system-x86_64 (カーネル実行)
#   - build-essential : リンカ等 (bootimage のビルドで使用)
RUN apt-get update \
    && DEBIAN_FRONTEND=noninteractive apt-get install -y --no-install-recommends \
        qemu-system-x86 \
        build-essential \
    && rm -rf /var/lib/apt/lists/*

USER vscode
RUN curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh -s -- -y
ENV PATH="/home/vscode/.cargo/bin:${PATH}"
