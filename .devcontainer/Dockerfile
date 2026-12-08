FROM ubuntu:26.04

ENV DEBIAN_FRONTEND=noninteractive
RUN apt update && apt install -y --no-install-recommends \
    build-essential \
    cmake \
    libgtest-dev \
    libgmock-dev \
    clang-tidy \
    valgrind \
    lcov \
    qemu-user \
    crossbuild-essential-armhf \
    ca-certificates \
    curl \
    git \
    openssh-client \
    gnupg2

ARG GTEST_VERSION=1.18.0
ADD cmake/toolchain/arm.cmake /opt/gtest/arm-toolchain.cmake
RUN cd /opt/gtest && \
    curl -sL https://github.com/google/googletest/archive/refs/tags/v${GTEST_VERSION}.tar.gz -o gtest.tar.gz && \
    tar -xf gtest.tar.gz && \
    cmake --toolchain=/opt/gtest/arm-toolchain.cmake -S googletest-${GTEST_VERSION} -B arm && \
    cmake --build arm && \
    rm -rf gtest.tar.gz googletest-${GTEST_VERSION} arm-toolchain.cmake

ADD --chown=root:root --chmod=755 .devcontainer/qemu-arm.sh /usr/bin/qemu-arm.sh
