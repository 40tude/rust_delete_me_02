FROM debian:bookworm-slim

RUN apt-get update && apt-get install -y \
    git curl build-essential ca-certificates gh \
    && rm -rf /var/lib/apt/lists/*

RUN useradd -m -s /bin/bash devuser \
    && mkdir -p /home/devuser/rust_target \
    && chown devuser:devuser /home/devuser/rust_target

WORKDIR /workspace
RUN chown devuser:devuser /workspace

USER devuser

ENV PATH="/home/devuser/.local/bin:$PATH"

RUN curl -fsSL https://claude.ai/install.sh | bash

RUN curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh -s -- -y
ENV PATH="/home/devuser/.cargo/bin:$PATH"

# Redirect target/ outside of /workspace to avoid OneDrive sync
RUN mkdir -p /home/devuser/.cargo \
    && printf '[build]\ntarget-dir = "/home/devuser/rust_target"' > /home/devuser/.cargo/config.toml