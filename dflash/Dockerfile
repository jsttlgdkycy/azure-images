# dflash (SpecForge fork) runtime image for the Azure Singularity cluster via rj.
# Package set = /mnt/a4ssd/enshuliu/dflash/req.txt (bus1 env, Python 3.12, torch 2.14.1+cu126).
# CUDA user-space libs come from the nvidia-*-cu12 pip wheels; the driver comes from the host.
FROM python:3.12-slim-bookworm

# security updates + tools the cluster / staging recipes need (bash, tar, rsync, curl, wget)
# gcc + libc6-dev: triton compiles its small C launcher at run time
RUN apt-get update && apt-get -y upgrade \
 && apt-get install -y --no-install-recommends rsync curl wget ca-certificates gcc libc6-dev procps \
 && rm -rf /var/lib/apt/lists/*

COPY req.txt /opt/req.txt
RUN pip install --no-cache-dir -U pip \
 && pip install --no-cache-dir -r /opt/req.txt --extra-index-url https://download.pytorch.org/whl/cu126 \
 && rm -rf /root/.cache \
 && python -c "import torch, transformers, triton; print('IMAGE_OK', torch.__version__, transformers.__version__, triton.__version__)"
