# ベースイメージの指定
FROM mcr.microsoft.com/vscode/devcontainers/python:3.9

# 必要なパッケージのインストール
RUN apt-get update && apt-get install -y \
    libgtk-3-dev \
    libnotify-dev \
    libgconf-2-4 \
    libnss3 \
    libxss1 \
    libasound2 \
    wget \
    fonts-noto-cjk

# Build時の引数を受け取る
ARG REMOTE_USER

# ユーザーを切り替え
USER ${REMOTE_USER}

# Quarto CLI のダウンロードとインストール
RUN sudo wget https://github.com/quarto-dev/quarto-cli/releases/download/v1.5.57/quarto-1.5.57-linux-amd64.tar.gz \
    && sudo mkdir -p /opt/quarto \
    && sudo tar -C /opt/quarto -xvzf quarto-1.5.57-linux-amd64.tar.gz \
    && sudo ln -s /opt/quarto/quarto-1.5.57/bin/quarto /usr/local/bin/quarto \
    && sudo rm quarto-1.5.57-linux-amd64.tar.gz

# プログラムをqmdファイルに組み込むためにpython環境を整える
RUN python -m pip install --upgrade pip \
    && python -m pip install jupyter

# Chromiumのインストール
RUN quarto install chromium

# TinyTeXのインストール
RUN quarto install tinytex

# TinyTeXで日本語を利用するための設定
RUN export PATH="$HOME/.TinyTeX/bin/x86_64-linux:$PATH" \
    && tlmgr install haranoaji