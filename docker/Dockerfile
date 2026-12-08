# LABEL Author="chen3feng"
# LABEL Version="2020.4"
# LABEL Description="Developer's Image"

FROM ubuntu

ARG DEBIAN_FRONTEND=nointeractive
ENV TZ=Asia/Shanghai

# After Ubuntu 24.04 (noble), /etc/apt/sources.list moved to
# /etc/apt/sources.list.d/ubuntu.sources and uses deb822 format, so only
# patch the old-style list when it exists.
RUN if [ -f /etc/apt/sources.list ]; then \
        sed -i s@/archive.ubuntu.com/@/mirrors.cloud.tencent.com/@g /etc/apt/sources.list; \
    fi && \
    apt-get -y update && \
    apt-get install -y \
        zsh git git-lfs \
        m4 libtool ninja-build cmake \
        python-is-python3 gcc g++ nasm \
        clang clang-tidy clang-format \
        default-jdk golang \
        man zip zlib1g-dev lzip \
        curl wget \
        vim

#nodejs npm golang rustc default-jdk php subversion ruby clang-format clang-tidy \
# curl -s https://get.sdkman.io | bash sdk install kotlin

RUN apt-get install -y \
        asciinema

RUN apt-get install -y \
        ccache distcc

COPY .bashrc /root/.bashrc
COPY .inputrc /root/.inputrc
COPY .vimrc /root/.vimrc

CMD ["/bin/bash"]

RUN apt-get install -y \
        python3-pip

# Ubuntu enables PEP 668 for the system Python, so pip needs
# --break-system-packages (or a venv) to install into it. A dev container
# wants a system-wide CLI, so opt out explicitly instead of silently failing.
RUN pip install --break-system-packages coverage
RUN pip install --break-system-packages pex
RUN apt-get install -y maven scala
RUN apt-get install -y gdb
