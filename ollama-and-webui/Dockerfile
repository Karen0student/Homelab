FROM ubuntu:26.04

ENV DEBIAN_FRONTEND=noninteractive
ENV HOME=/home/ubuntu
# ENV OLLAMA_HOST=0.0.0.0:11434

RUN apt-get update && apt-get install -y \
    zstd \
    curl \
    nano \
    htop \
    btop \
    nvtop \
    iotop \
    sudo \
    python3-venv \
    python3-pip \
    wget \
    build-essential \
    cmake \
    git \
    ca-certificates \
    && rm -rf /var/lib/apt/lists/*

RUN echo 'ubuntu:ubuntu' | chpasswd && \
    usermod -aG sudo ubuntu && \
    echo 'ubuntu ALL=(ALL) NOPASSWD:ALL' > /etc/sudoers.d/ubuntu && \
    chmod 440 /etc/sudoers.d/ubuntu

# Install Ollama
RUN curl -fsSL https://ollama.com/install.sh | sh

# Use the existing persistent model directory
RUN mkdir -p /home/ubuntu/.ollama /workspace && \
    chown -R ubuntu:ubuntu /home/ubuntu /workspace

WORKDIR /workspace

# EXPOSE 11434

# Keep Ollama running as the container's main process
ENTRYPOINT ["ollama"]
CMD ["serve"]
