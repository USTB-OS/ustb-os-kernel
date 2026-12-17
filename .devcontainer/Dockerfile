FROM mcr.microsoft.com/devcontainers/base:bookworm

RUN apt-get update \
    && apt-get install -y --no-install-recommends \
        binutils-riscv64-unknown-elf \
        build-essential \
        gcc-riscv64-unknown-elf \
        qemu-system-misc \
        wget \
    && rm -rf /var/lib/apt/lists/*

USER vscode
ENV PATH="/home/vscode/.cargo/bin:${PATH}"

RUN wget --https-only --secure-protocol=TLSv1_2 --progress=dot:mega \
        -O /tmp/rustup-init \
        "https://static.rust-lang.org/rustup/dist/$(uname -m)-unknown-linux-gnu/rustup-init" \
    && chmod +x /tmp/rustup-init \
    # Declare RUSTUP_TERM_PROGRESS_WHEN=always to force progress bar output in devcontainer build logs
    && RUSTUP_TERM_PROGRESS_WHEN=always /tmp/rustup-init \
        -y --no-modify-path --profile minimal \
        --default-toolchain nightly-2026-01-01 \
        --target riscv64gc-unknown-none-elf \
        --component rust-src,llvm-tools-preview \
    && rm /tmp/rustup-init

RUN cargo install cargo-binutils --version 0.4.0 --locked
