FROM cachyos/cachyos:latest

RUN pacman -Syu --noconfirm && \
    pacman -S --noconfirm \
    base-devel \
    cmake \
    ninja \
    git \
    gcc \
    clang \
    python \
    curl \
    zip \
    unzip \
    tar

# our fork of buildcache: correct precompiled headers of gcc and clang
#TEMP back to the package when upstream has the fix
ARG BUILDCACHE_URL=https://github.com/codethinki/buildcache/releases/download/v0.33.2-cth.2
RUN curl -fsSL $BUILDCACHE_URL/buildcache-linux-amd64.tar.gz | tar -xz -C /opt && \
    ln -s /opt/buildcache/bin/buildcache /usr/local/bin/buildcache && \
    buildcache --version
