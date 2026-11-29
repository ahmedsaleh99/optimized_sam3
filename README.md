[![Python Version](https://img.shields.io/badge/python-3.12-blue.svg)](https://www.python.org/)
[![License](https://img.shields.io/badge/license-MIT-green.svg)](LICENSE)
[![Build Status](https://github.com/ahmedsaleh99/optimized_sam3/actions/workflows/docker-ci.yml/badge.svg)](https://github.com/ahmedsaleh99/optimized_sam3/actions/workflows/docker-ci.yml)

# SAM 3 Optimization

This repository explores how SAM 3 works under the hood and experiments with
optimizing its video inference pipeline. The goal is to make video inference
more flexible and easier to adapt, profile, and optimize for different use
cases and hardware constraints.

> [!IMPORTANT]
> SAM 3 is a gated model. Before running code that downloads its weights or
> configuration, request access to the
> [SAM 3 repository on Hugging Face](https://huggingface.co/facebook/sam3),
> accept its access conditions, and authenticate inside the container with an
> approved Hugging Face account. Access to this GitHub repository and access
> to the gated model are granted separately.

## Development philosophy

This project follows the philosophy of [DLDevTemplate](https://github.com/ahmedsaleh99/DLDevTemplate). We keep the development environment isolated and reproducible with Docker, and pin upstream code with Git submodules so experiments can be rerun against the same dependencies. See the [DLDevTemplate repository](https://github.com/ahmedsaleh99/DLDevTemplate) for the general development setup and workflow.

## Open in VS Code

1. On the Docker host, install Git, Docker, and NVIDIA Container Toolkit.
   The Dev Container requires an NVIDIA GPU with a driver compatible with
   CUDA 12.8.
2. Install the **Dev Containers** extension in VS Code. Clone this repository
   and open its root folder in VS Code. If you use **Remote - SSH**, open the
   folder on the remote Docker host.
3. From the repository root on the Docker host, run
   `bash scripts/prepare_ssh_agent.sh` to load your SSH key. If your key is
   stored somewhere other than `~/.ssh/id_ed25519`, set `DLDEV_SSH_KEY` to
   its path when running the script.
4. Open the Command Palette and select
   **Dev Containers: Reopen in Container**. VS Code initializes the pinned
   SAM 3 submodule, builds the image, and opens the workspace with GPU access.
5. Before downloading model weights, run `hf auth login` in the VS Code
   terminal inside the container using an account with SAM 3 access.
