FROM ubuntu:26.04 AS base

WORKDIR /usr/src/monad-bft

RUN apt update && apt install -y \
  binutils \
  ca-certificates \
  curl \
  iproute2 \
  pkg-config \
  gnupg \
  software-properties-common \
  wget \
  git \
  python-is-python3 \
  cgroup-tools \
  libstdc++-15-dev \
  gcc-15 \
  g++-15

RUN apt update && apt install -y \
  libboost-atomic1.83.0 \
  libboost-container1.83.0 \
  libboost-fiber1.83.0 \
  libboost-filesystem1.83.0 \
  libboost-graph1.83.0 \
  libboost-json1.83.0 \
  libboost-regex1.83.0 \
  libboost-stacktrace1.83.0

RUN apt update && apt install -y \
  libabsl-dev \
  libarchive-dev \
  libbenchmark-dev \
  libbrotli-dev \
  libcap-dev \
  libcgroup-dev \
  libcli11-dev \
  libcrypto++-dev \
  libgmock-dev \
  libgmp-dev \
  libgtest-dev \
  libhugetlbfs-dev \
  libmagicenum-dev \
  libmimalloc-dev \
  libsecp256k1-dev \
  libtbb-dev \
  liburing-dev \
  libzstd-dev

FROM base AS builder

RUN apt update && apt install -y \
  cmake \
  clang \
  libssl-dev

RUN apt update && apt install -y \
  libboost-fiber1.83-dev \
  libboost-graph1.83-dev \
  libboost-json1.83-dev \
  libboost-stacktrace1.83-dev \
  libboost1.83-dev

# install cargo
ARG CARGO_ROOT="/root/.cargo"
RUN curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | bash -s -- -y
ENV PATH="${CARGO_ROOT}/bin:$PATH"
RUN rustup toolchain install 1.97.1-x86_64-unknown-linux-gnu

ENV TRIEDB_TARGET=triedb_driver

# RPC lives in category-labs/monad-services since monad-bft v0.17.0. We build that tag here,
# resolving every monad-bft and monad (execution) crate it pulls from category-labs to the
# copy in this repository, so the RPC runs the exact code (and execution fork) the node does.
ARG MONAD_SERVICES_TAG=v0.1.1

ARG GIT_TAG_VERSION
RUN test -n "$GIT_TAG_VERSION"
ENV MONAD_VERSION=$GIT_TAG_VERSION

ARG GIT_COMMIT=""
ARG GIT_BRANCH=""
ARG GIT_TAG=""
ARG GIT_MODIFIED="false"

ENV GIT_COMMIT=$GIT_COMMIT
ENV GIT_BRANCH=$GIT_BRANCH
ENV GIT_TAG=$GIT_TAG
ENV GIT_MODIFIED=$GIT_MODIFIED

# Builder
COPY . /usr/src/monad-bft
RUN git clone --depth 1 --branch "$MONAD_SERVICES_TAG" https://github.com/category-labs/monad-services.git /usr/src/monad-services
WORKDIR /usr/src/monad-services

# Point every category-labs git dependency at the local checkout: monad-bft crates at the
# root of this repository, monad (execution) crates at the `monad-execution` submodule. The
# build does not pass `--locked`, since the resolved sources differ from the upstream lock file.
RUN sed -Ei \
      -e 's|^([a-z0-9_-]+)( *)= \{ git = "https://github.com/category-labs/monad-bft", rev = "[0-9a-f]+" \}|\1\2= { path = "/usr/src/monad-bft/\1" }|' \
      -e 's|^([a-z0-9_-]+)( *)= \{ git = "https://github.com/category-labs/monad", rev = "[0-9a-f]+" \}|\1\2= { path = "/usr/src/monad-bft/monad-execution/rust/crates/\1" }|' \
      Cargo.toml \
    && ! grep -n 'git = "https://github.com/category-labs' Cargo.toml

# The execution C++ precompiled header includes <evmc/evmc.h> but the monad_core target does not
# get the evmc include directory from CMake, so hand it to the compiler. Set the commit hash too:
# the build context has no .git for CMake to ask.
ENV GIT_COMMIT_HASH=$GIT_TAG_VERSION
RUN ASMFLAGS="-march=haswell" CFLAGS="-march=haswell -fno-omit-frame-pointer" CXXFLAGS="-march=haswell -fno-omit-frame-pointer -isystem /usr/src/monad-bft/monad-execution/third_party/evmc/include" \
    RUSTFLAGS="-C target-cpu=haswell -C force-frame-pointers=yes" CC=gcc-15 CXX=g++-15 cargo build --release -p monad-rpc --bin monad-rpc && \
    mv target/release/monad-rpc /usr/src/monad-bft/rpc && \
    cd /usr/src/monad-bft && \
    cp `ls -Lt $(find /usr/src/monad-services/target/release | grep -e "libtriedb_driver.so")` . && \
    ldd $(ls -Lt $(find /usr/src/monad-services/target/release | grep -e "libtriedb_driver.so")) | docker/filter-dependent-shared-objects.py | xargs -I {} cp {} .

# Runner
FROM base AS runner

WORKDIR /usr/src/monad-bft
ENV LD_LIBRARY_PATH="/usr/local/lib:$LD_LIBRARY_PATH"
ENV RUST_LOG=info
ENV RUST_BACKTRACE=1

COPY --from=builder /usr/src/monad-bft/rpc /usr/local/bin/monad-rpc
COPY --from=builder /usr/src/monad-bft/*.so /usr/local/lib
COPY --from=builder /usr/src/monad-bft/*.so.* /usr/local/lib
